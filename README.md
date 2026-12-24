# Daedalus

[![CI](https://github.com/fas0ftware/daedalus/actions/workflows/ci.yml/badge.svg)](https://github.com/fas0ftware/daedalus/actions/workflows/ci.yml)
![Version](https://img.shields.io/badge/version-0.2.1-blue)
![Python](https://img.shields.io/badge/python-3.10%2B-yellow)
![License](https://img.shields.io/badge/license-MIT-green)

A personal coding assistant on Telegram and in the browser, powered by Claude. Ask a coding question or give it a task; when running code helps (calculations, checking a snippet, data wrangling) it executes Python in a **locked-down Docker sandbox** and answers with the verified result. It is the "heavy work" partner of the JUDA home assistant.

![Daedalus Web: two answers, each with the sandbox run that verified it, and the chat folder with the file the code wrote](docs/web.png)

<sub>Daedalus Web with `--demo`: the replies are scripted, the code really ran in the Docker sandbox.</sub>

![Sandbox isolation check](docs/sandbox.svg)

## How it works

```
Telegram ──► owner check, rate limit ──► Agent (Claude Messages API, tool use)
                                            │ run_python(code)
                                            ▼
                         docker run --network none --read-only --cap-drop ALL
                         --memory 256m --cpus 0.5 --pids-limit 64, non-root,
                         hard timeout, only this chat's folder mounted
```

- One conversation per chat (`/reset` starts over), trimmed so it never grows without bound.
- At most 8 sandbox runs per request, then Claude must answer with what it has; if it keeps calling the tool anyway, the request is stopped.
- One request at a time per chat: a second message waits for the first instead of mixing into its conversation.
- If a request fails (API or Docker error), the conversation is restored to how it was, so the chat keeps working.
- When the history is trimmed, older thinking blocks are dropped too, so newer models (e.g. `claude-opus-5-5`) accept the trimmed conversation.
- Long answers are split under Telegram's message limit.

## Security

- **Owner only:** messages from users not in `ALLOWED_USER_ID` are ignored and logged.
- **Sandbox:** no network, read-only root filesystem, no Linux capabilities, `no-new-privileges`, never root, 256 MB RAM (no swap), half a CPU, 64 processes, killed after the timeout; code goes in through stdin, never through a shell. The live check above shows the network blocked, the root filesystem read-only, an endless loop and a 600 MB allocation killed.
- **Limits:** 30 requests per hour per user (configurable), 8000-character messages, 20 kB code, 4 kB output per run.
- **Output flood:** the container's memory limit does not cover what it prints into the pipe, so Daedalus reads at most 64 kB of stdout and stderr each; code that prints more is stopped at once (`docker kill` by container name) instead of filling the bot's memory. A run that hits the time limit is stopped the same way, so no container is left behind.
- The bot token never appears in logs (the HTTP client's request logging is silenced). Keys live only in `.env` (git-ignored).

## Setup

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
docker build -t daedalus-sandbox sandbox/
cp .env.example .env      # TELEGRAM_TOKEN, ALLOWED_USER_ID, ANTHROPIC_API_KEY
python -m app.main
```

| Variable | Default | Meaning |
|---|---|---|
| `TELEGRAM_TOKEN` | – | from @BotFather |
| `ALLOWED_USER_ID` | – | your Telegram user id (comma-separated for several) |
| `ANTHROPIC_API_KEY` | – | Anthropic API key |
| `CLAUDE_MODEL` | `claude-haiku-5-5` | any current Claude model, e.g. `claude-opus-5-5` for harder tasks |
| `CLAUDE_EFFORT` | `medium` | `low` … `max`: more effort means deeper reasoning and more tokens |
| `DAEDALUS_REQUESTS_PER_HOUR` | 30 | rate limit |
| `DAEDALUS_SANDBOX_TIMEOUT` | 20 | seconds per code run |

### Web interface

```bash
python -m app.web             # http://127.0.0.1:8745, needs ANTHROPIC_API_KEY and Docker, no Telegram token
python -m app.web --demo      # no API key: two scripted questions, the code still runs in the sandbox
```

Chats in a sidebar, each with its own sandbox folder (`workspace/chat-9000001`, ...). Every answer
shows the sandbox runs behind it: output and exit code, and the exact code on demand. Files
the code wrote can be downloaded. Same agent, sandbox and limits as the bot; one request at a
time per chat. It listens on 127.0.0.1 only, accepts requests only from its own page (Host and
Origin checks), sends a strict Content-Security-Policy and renders model output as text (code
blocks are built as elements, never as HTML). Downloads are limited to plain files directly in
the chat's folder.

## Tests

The agent loop is tested against a fake Claude client (tool calls, results returned together, error results, step limit and runaway loops, refusals, paused and truncated turns, history trimming, rollback after errors, one request at a time per chat), the sandbox command and wrapper without Docker, and the web interface (runs shown with their code, errors kept in the chat, busy chats, the demo script, web settings, file downloads that cannot leave the chat folder, Host/Origin guards); the isolation check above was run against real Docker.

```bash
pip install -r requirements-dev.txt && python -m pytest -v
```

![Test results](docs/test-results.svg)

![Security scan](docs/security-scan.svg)

## Project layout

```
app/main.py               entry point
app/config.py             settings from .env
app/security.py           owner check, rate limit, input checks
app/sandbox.py            Docker sandbox runner
app/agent/core.py         Claude tool-use loop with the run_python tool
app/handlers/telegram.py  Telegram commands and messages
app/web.py, web_base.py   Daedalus Web (local browser interface)
app/static/               its page, script and styles
sandbox/Dockerfile        sandbox image (Python 3.12, numpy, pandas)
```

## Changelog

- **0.2.1** – An empty answer from the model now reaches you as a short note instead of nothing (Telegram refuses empty messages, so the reply was lost). The Telegram side is fully covered by tests with a fake bot.

- **0.2.0** – Daedalus Web: the assistant in the browser with chats, sandbox runs shown with their output and code, chat-folder downloads, and a `--demo` mode that needs no API key.

- **0.1.2** – Sandbox output is read in a stream and capped at 64 kB per stream; a run that prints more is stopped immediately. Before, the whole output was buffered in the bot before being cut to 4 kB: a measured 400 MB flood took the bot to 1.16 GB of memory (now 17 MB). Timed-out runs now stop their container by name (killing the `docker` client alone left it running).

- **0.1.1** – Fixes: concurrent messages in one chat no longer corrupt the conversation; a failed request no longer breaks the chat; a model that ignores the step limit is stopped; history trimming is accepted by newer models; edited messages no longer crash the handler; numeric settings are validated; workspace is writable when run as root.
- **0.1.0** – First working version: Telegram bot, Claude agent with a sandboxed Python tool, owner-only access, rate limit, tests, CI. (Before: an empty skeleton.)

---

Part of the **FA Software** projects. Licensed under the [MIT License](LICENSE).
