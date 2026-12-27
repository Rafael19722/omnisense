<h1 align="center">OmniSense</h1>

<p align="center">
  Monitoramento de cadeia fria com histórico que não dá pra adulterar em silêncio.
</p>

<p align="center">
  <strong>Português</strong> · <a href="README.en.md">English</a> · <a href="https://portifolio.rafaelrangelalmeida.com/#omnisense">Demonstração interativa</a>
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

![Painel do OmniSense com três sensores; o de insulinas está em alerta, a 9,8 °C](assets/dashboard.png)

Vacina e insulina estragam fora da faixa de temperatura. O OmniSense recebe as leituras dos sensores, mostra tudo ao vivo e avisa quando algo sai do normal.

Guardar a leitura é a parte fácil. O difícil é provar, meses depois, que ninguém mexeu nela, **nem quem tem acesso ao banco**.

> [!NOTE]
> O código da plataforma é privado. Este repositório apresenta a arquitetura e as decisões. Uma versão inicial do serviço de ingestão em Go está aberta em [sensor-ingestion-go](https://github.com/Rafael19722/sensor-ingestion-go).

## Tentando fraudar uma leitura

Um sensor registrou 8,60 °C, acima do limite de 8 °C. Tentei trocar o valor por 5,10 °C, com mais privilégio a cada tentativa. O resultado, num ambiente de teste com dados de exemplo:

| Quem tenta | O que acontece |
|---|---|
| A aplicação, com `UPDATE` | O banco nega: `permission denied for table sensor_readings` |
| O dono do banco, com `UPDATE` | A trigger recusa: `append-only: UPDATE ... is not allowed` |
| O dono do banco, com as triggers desligadas | A edição passa, mas a verificação acusa a leitura 27: `hash mismatch (content altered)` |
| O dono do banco, recalculando todos os hashes | A cadeia volta a fechar, mas a assinatura do sensor na leitura 27 fica inválida |

Para fraudar a última etapa seria preciso a chave privada, que fica no ESP32 e nunca passa pelo servidor.

## Arquitetura

```mermaid
flowchart LR
    S["ESP32<br/>assina a leitura"] -->|HTTP| I["ingestion-go<br/>valida e classifica"]
    I -->|todas as leituras| Q1[["sensor_queue"]]
    I -->|só as significativas| Q2[["sensor_queue_python"]]
    Q1 --> G["api-gateway · NestJS<br/>persiste e encadeia"]
    Q2 --> W["worker-python<br/>detecta desvios"]
    W --> Q3[["alerts_queue"]]
    Q3 --> G
    G --> DB[("TimescaleDB")]
    G -->|WebSocket| D["web-dashboard · Next.js"]
    G -.->|hash do estado| B["Bitcoin<br/>via OpenTimestamps"]
```

| Serviço | Responsabilidade |
|---|---|
| **ingestion-go** | Autentica o dispositivo, confere a assinatura e publica na fila. Não acessa o banco. |
| **api-gateway** | API REST e WebSocket, organizações e papéis, gravação das leituras e verificação da cadeia. |
| **worker-python** | Analisa as leituras e publica alertas. Lê o banco com um usuário somente leitura. |
| **web-dashboard** | Leituras ao vivo, tratamento de desvios e relatório de fechamento diário. |

O sistema não é preso a temperatura. As métricas vêm de um catálogo (umidade, CO₂, pressão e outras), e cada sensor define quais monitora e em que faixa.

## Como a prova funciona

```mermaid
flowchart LR
    A["Leitura 26<br/>hash A"] --> B["Leitura 27<br/>hash B = sha256(A + leitura + assinatura)"]
    B --> C["Leitura 28<br/>hash C = sha256(B + leitura + assinatura)"]
    C -.-> D["Âncora no Bitcoin"]
```

1. **O sensor assina.** Cada ESP32 gera o próprio par de chaves ed25519 e assina a leitura antes de enviar.
2. **O texto original é preservado.** O valor trafega como string: `"4.50"` nunca vira `4.5`, porque um byte diferente invalidaria o hash.
3. **O banco só aceita inserção.** Triggers bloqueiam `UPDATE` e `DELETE`, e a aplicação não é dona das tabelas, então não consegue removê-las.
4. **Cada leitura carrega o hash da anterior.** Mudar ou apagar uma quebra todas as seguintes.
5. **O estado é ancorado fora do sistema.** O hash vai para o Bitcoin via OpenTimestamps, e a prova confirmada sai por e-mail todo dia. Um auditor confere com `sha256sum` e `ots verify`, sem precisar confiar em mim.

## Do alerta à decisão

Três detectores analisam as leituras, cada um para um tipo de problema. O de tendência vem ligado só para temperatura:

| Detector | Pega | Técnica |
|---|---|---|
| Fora da faixa | A temperatura passou do limite | Média móvel |
| Tendência | Vai passar do limite em até 60 minutos | Regressão linear, só com R² suficiente |
| Anomalia | Está na faixa, mas estranho para aquele sensor | Z-score robusto (mediana e MAD) |

Todo alerta vira um desvio, que alguém precisa investigar e encerrar. Encerrar exige senha, o significado da assinatura e uma justificativa, num fluxo inspirado na norma 21 CFR Part 11. Senha errada também fica registrada.

<p align="center">
  <img width="38%" alt="Assinatura eletrônica recusada por senha incorreta" src="assets/signature.png">
  &nbsp;
  <img width="54%" alt="Histórico assinado do desvio, com a tentativa que falhou" src="assets/history.png">
</p>

## Decisões que podiam ter sido outras

<details>
<summary><strong>ed25519 em vez de HMAC</strong></summary>
<br>

HMAC usa a mesma chave para assinar e conferir, então o servidor conseguiria forjar leituras. Com ed25519 ele só tem a chave pública: confere, mas não assina.

</details>

<details>
<summary><strong>A assinatura entra no hash</strong></summary>
<br>

Se ela ficasse só ao lado do registro, alguém com privilégio apagaria todas as assinaturas sem quebrar a cadeia.

</details>

<details>
<summary><strong>A chave pública viaja no token</strong></summary>
<br>

O serviço em Go confere a assinatura com a chave que já vem no JWT do dispositivo. Não precisa de banco nem de cache no caminho mais movimentado do sistema.

</details>

<details>
<summary><strong>Nem toda leitura é gravada</strong></summary>
<br>

O painel recebe todas. O banco guarda a primeira de cada janela de 5 minutos e as que variaram além do limite da métrica. A comparação é com a última leitura **gravada**, então uma subida lenta acaba registrada em vez de passar despercebida.

</details>

<details>
<summary><strong>Estatística robusta no lugar de Isolation Forest</strong></summary>
<br>

A primeira versão usava Isolation Forest. Com uma única variável, ele virava um corte por quantil com cerca de 5% de falso positivo garantido. O MAD é determinístico e dá para explicar num quadro.

</details>

## O que isso não resolve

- A cadeia prova que o dado não mudou depois da assinatura. Um sensor descalibrado ou fora da geladeira assina um valor errado do mesmo jeito.
- A confirmação no Bitcoin leva horas. Até lá, a prova fica pendente.
- Senha compartilhada é problema de processo, e nenhum código resolve.
- O fluxo se inspira na 21 CFR Part 11, mas o sistema não passou por certificação.

## Autor

**Rafael Rangel** · [Portfólio](https://portifolio.rafaelrangelalmeida.com) · [LinkedIn](https://www.linkedin.com/in/rafael-rangel1/) · [GitHub](https://github.com/Rafael19722)
