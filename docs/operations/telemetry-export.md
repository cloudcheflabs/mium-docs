# OpenTelemetry Export

Mium can send its own logs, traces and metrics to any receiver that speaks **OpenTelemetry (OTLP over HTTP)**: Ontul
Telemetry, an OpenTelemetry Collector, or another product. It is **off by default**.

## Turning it on

Open **Settings > OpenTelemetry Export** in the admin console as an administrator.

| Field | |
|---|---|
| **Endpoint** | Base address of the receiver, such as `http://ontul.example:4318`. `/v1/logs`, `/v1/traces` and `/v1/metrics` are added |
| **Token** | Sent as `Authorization: Token …`. A value with a space is sent as it is (`Bearer …`). Stored encrypted and never shown again; enter it anew when the endpoint changes |
| **Logs**, **Traces**, **Metrics** | What to send |
| **Least severe log level** | What is below is not sent. The log files do not change |
| **Share of traces** | Share of traces sent, 0 to 1 |
| **Metrics every (seconds)** | Seconds between two sends |

**Send a test line** sends one log line with what is on the screen and shows the receiver's answer. **Save** applies to every
node without a restart, and the table below shows for each node what was sent, what was dropped and the last error.

For Ontul Telemetry, use the token of an Ontul access key whose user is allowed `telemetry:Write` on
`telemetry:signal:*`.

## What is sent

- **Traces**: requests, agent turns, model calls (provider, model, token counts, duration) and tool calls. A call to Ontul passes the trace on.
- **Metrics**: number and duration of requests and model calls, and tokens used.
- **Logs**: Mium's own log lines.

Questions, answers, SQL and keys are never put into a trace or a metric. Log lines of the parts that handle conversations
are not sent either; `mium.otel.export.excludeLoggers` lists them. Empty that list only for a receiver that may hold
conversations.

## When the receiver is slow or down

Mium never waits for it. Data is queued in memory up to a fixed size and tried again for a while; what does not fit is
dropped and counted on the screen. The local log files stay complete.

## Settings

The keys `mium.otel.export.*` in `mium.properties` are the defaults until something is saved on the console.

| Key | Default |
|---|---|
| `mium.otel.export.enabled` | `false` |
| `mium.otel.export.endpoint`, `mium.otel.export.token` | empty |
| `mium.otel.export.logs`, `mium.otel.export.traces`, `mium.otel.export.metrics` | `true` |
| `mium.otel.export.logLevel` | `INFO` |
| `mium.otel.export.sampleRatio` | `1` |
| `mium.otel.export.metricsIntervalSeconds` | `60` |
