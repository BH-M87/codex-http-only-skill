# Codex HTTP-only Skill

A reusable Codex Skill for diagnosing repeated startup reconnects and switching the OpenAI Responses transport from WebSocket to HTTP when appropriate.

一个用于诊断 Codex 启动时反复重连，并在合适情况下切换为 HTTP-only 传输的 Skill。

## Symptoms / 适用症状

- Codex repeatedly displays `Reconnecting... 2/5` through `5/5`.
- WebSocket attempts fail before Codex falls back to HTTP.
- Your network frequently blocks or interrupts WebSocket connections.
- You explicitly want the Responses API to use HTTP only.

## Install / 安装

```bash
git clone https://github.com/BH-M87/codex-http-only-skill.git
mkdir -p ~/.agents/skills
cp -R codex-http-only-skill/skills/fixing-codex-websocket-reconnect ~/.agents/skills/
```

Restart Codex, then invoke:

```text
$fixing-codex-websocket-reconnect
```

## What It Configures / 配置内容

The Skill diagnoses the connection first. When WebSocket transport is the cause, it adds a dedicated provider to `~/.codex/config.toml`:

```toml
model_provider = "openai_http"

[model_providers.openai_http]
name = "OpenAI HTTP only"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = false
```

It then verifies the result with:

```bash
TERM=xterm-256color codex doctor --summary --ascii
```

Expected checks include:

- Codex configuration loads successfully.
- Responses WebSocket is disabled for the active provider.
- The active provider endpoint is reachable over HTTP.

## Important

This is a troubleshooting workflow, not a recommendation to disable WebSockets for every installation. The Skill checks the symptom first and preserves unrelated Codex settings.

## License

[MIT](LICENSE)
