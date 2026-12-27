<h1 align="center">OmniSense</h1>

<p align="center">
  Cold-chain monitoring with a history nobody can quietly rewrite.
</p>

<p align="center">
  <a href="README.md">Português</a> · <strong>English</strong> · <a href="https://portifolio.rafaelrangelalmeida.com/en/#omnisense">Interactive demo</a>
</p>

<p align="center">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="RabbitMQ" src="https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white">
  <img alt="TimescaleDB" src="https://img.shields.io/badge/TimescaleDB-FDB515?logo=timescale&logoColor=black">
  <img alt="ESP32" src="https://img.shields.io/badge/ESP32-E7352C?logo=espressif&logoColor=white">
</p>

![OmniSense dashboard with three sensors; the insulin one is in alert at 9.8 °C](assets/dashboard.png)

Vaccines and insulin spoil outside their temperature range. OmniSense takes in sensor readings, shows them live and warns people when something looks wrong.

Storing a reading is the easy part. The hard part is proving, months later, that nobody touched it, **including whoever has database access**.

> [!NOTE]
> The platform's code is private. This repository presents its architecture and decisions. An early version of the Go ingestion service is open at [sensor-ingestion-go](https://github.com/Rafael19722/sensor-ingestion-go).

## Trying to forge a reading

A sensor recorded 8.60 °C, above the 8 °C limit. I tried to change it to 5.10 °C, with more privilege on each attempt. These are the results from a test environment with sample data:

| Who tries | What happens |
|---|---|
| The application, with `UPDATE` | The database denies it: `permission denied for table sensor_readings` |
| The database owner, with `UPDATE` | The trigger refuses: `append-only: UPDATE ... is not allowed` |
| The database owner, with triggers disabled | The edit goes through, but verification flags reading 27: `hash mismatch (content altered)` |
| The database owner, recomputing every hash | The chain closes again, but the sensor's signature on reading 27 is now invalid |

Getting past that last step would take the private key, which lives on the ESP32 and never reaches the server.

## Architecture

```mermaid
flowchart LR
    S["ESP32<br/>signs the reading"] -->|HTTP| I["ingestion-go<br/>validates and classifies"]
    I -->|every reading| Q1[["sensor_queue"]]
    I -->|significant ones only| Q2[["sensor_queue_python"]]
    Q1 --> G["api-gateway · NestJS<br/>stores and chains"]
    Q2 --> W["worker-python<br/>detects deviations"]
    W --> Q3[["alerts_queue"]]
    Q3 --> G
    G --> DB[("TimescaleDB")]
    G -->|WebSocket| D["web-dashboard · Next.js"]
    G -.->|state hash| B["Bitcoin<br/>via OpenTimestamps"]
```

| Service | Responsibility |
|---|---|
| **ingestion-go** | Authenticates the device, checks the signature and publishes to the queue. Has no database access. |
| **api-gateway** | REST and WebSocket API, organizations and roles, reading storage and chain verification. |
| **worker-python** | Analyzes readings and publishes alerts. Reads the database through a read-only user. |
| **web-dashboard** | Live readings, deviation handling and the daily closing report. |

The system is not tied to temperature. Metrics come from a catalog (humidity, CO₂, pressure and others), and each sensor defines which ones it monitors and within what range.

## How the proof works

```mermaid
flowchart LR
    A["Reading 26<br/>hash A"] --> B["Reading 27<br/>hash B = sha256(A + reading + signature)"]
    B --> C["Reading 28<br/>hash C = sha256(B + reading + signature)"]
    C -.-> D["Bitcoin anchor"]
```

1. **The sensor signs.** Each ESP32 generates its own ed25519 key pair and signs the reading before sending it.
2. **The original text is preserved.** Values travel as strings: `"4.50"` never becomes `4.5`, because one different byte would invalidate the hash.
3. **The database only accepts inserts.** Triggers block `UPDATE` and `DELETE`, and the application does not own the tables, so it cannot remove them.
4. **Each reading carries the previous one's hash.** Changing or deleting one breaks all that follow.
5. **The state is anchored outside the system.** The hash goes to Bitcoin through OpenTimestamps, and the confirmed proof is emailed out every day. An auditor checks it with `sha256sum` and `ots verify`, without having to trust me.

## From alert to decision

Three detectors analyze the readings, each for a different kind of problem. The trend one is on for temperature only by default:

| Detector | Catches | Technique |
|---|---|---|
| Out of range | The temperature crossed the limit | Rolling average |
| Trend | It will cross the limit within 60 minutes | Linear regression, only with a sufficient R² |
| Anomaly | It is in range, but odd for that sensor | Robust z-score (median and MAD) |

Every alert becomes a deviation that someone has to investigate and close. Closing one requires a password, the meaning of the signature and a justification, in a flow inspired by 21 CFR Part 11. Wrong passwords are recorded too.

<p align="center">
  <img width="38%" alt="Electronic signature refused because of a wrong password" src="assets/signature.png">
  &nbsp;
  <img width="54%" alt="Signed history of the deviation, including the failed attempt" src="assets/history.png">
</p>

## Decisions that could have gone another way

<details>
<summary><strong>ed25519 instead of HMAC</strong></summary>
<br>

HMAC uses the same key to sign and verify, so the server could forge readings. With ed25519 it only holds the public key: it can verify, but not sign.

</details>

<details>
<summary><strong>The signature goes into the hash</strong></summary>
<br>

If it merely sat next to the record, a privileged user could strip every signature without breaking the chain.

</details>

<details>
<summary><strong>The public key travels in the token</strong></summary>
<br>

The Go service checks the signature with the key already in the device's JWT. The busiest path in the system needs neither a database nor a cache.

</details>

<details>
<summary><strong>Not every reading is stored</strong></summary>
<br>

The dashboard gets all of them. The database keeps the first of each 5-minute window plus any that moved past the metric's threshold. The comparison is against the last **stored** reading, so a slow rise ends up recorded instead of going unnoticed.

</details>

<details>
<summary><strong>Robust statistics instead of Isolation Forest</strong></summary>
<br>

The first version used Isolation Forest. With a single variable, it became a quantile cutoff with a guaranteed false-positive rate of about 5%. MAD is deterministic and can be explained on a whiteboard.

</details>

## What this does not solve

- The chain proves the data did not change after it was signed. A miscalibrated sensor, or one left outside the fridge, signs a wrong value all the same.
- Bitcoin confirmation takes hours. Until then, the proof is pending.
- Shared passwords are a process problem that no code can fix.
- The flow is inspired by 21 CFR Part 11, but the system has not been certified.

## Author

**Rafael Rangel** · [Portfolio](https://portifolio.rafaelrangelalmeida.com/en/) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
