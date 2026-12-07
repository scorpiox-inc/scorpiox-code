# Using the OpenAI Provider

You already have a model server. Maybe it is a llama.cpp box in the corner of the lab, maybe a vLLM cluster serving a 70B model, maybe an SGLang endpoint that your team maintains. The question is how to put SCORPIOX CODE on top of it — and the answer is one setting: `PROVIDER=openai`.

The OpenAI provider is SCORPIOX CODE's universal, bring-your-own-server path. Any backend that speaks the OpenAI Chat Completions API (`/v1/chat/completions`) works: llama.cpp, vLLM, SGLang, Ollama, LM Studio, Azure OpenAI, or a managed OpenAI endpoint. There is no per-vendor plugin to install and no OAuth dance — you point SCORPIOX CODE at a base URL, optionally add an API key, and go.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** set `PROVIDER=openai`, set `OPENAI_BASE_URL` to your server, name a model, and every Chat Completions-compatible backend becomes a valid SCORPIOX CODE backend.

---

## How it works

SCORPIOX CODE ships a small stateless translator, `scorpiox-openai`, that converts requests to and from the OpenAI Chat Completions format on the fly. It reads a request on standard input, calls your server, and writes the answer back out — no daemon, no listener, no second process to babysit. Three practical consequences:

- **Nothing to keep running.** The translator lives only for the duration of a request. Your model server is the only long-lived piece.
- **Any `/v1/chat/completions` endpoint.** SCORPIOX CODE appends `/v1/chat/completions` to whatever base URL you give it, so you supply the origin (`http://gpu-box:8080`), with or without a trailing `/v1` — both forms are accepted.
- **Auth is optional.** Local servers on your own network usually need no key at all; hosted services do.

---

## Configure it

### The guided way: `scorpiox-openai-login`

The fastest path is the setup wizard:

```
scorpiox-openai-login
```

It asks a handful of questions, probes your endpoint as you go, and writes a ready-to-use profile:

1. **Base URL** — official OpenAI, a private OpenAI-compatible server, or custom.
2. **API key** — masked input, stored with `0600` permissions. Skippable for local servers.
3. **Model** — it fetches `GET /v1/models` from your endpoint and lets you pick from the real list, so model-id typos are impossible. Typing a name by hand also works.
4. **Streaming** — `1` shows prompt/generation speed statistics; `0` shows end-to-end time only.
5. **Live test** — one tiny completion is sent through the exact final configuration before anything is saved.
6. **Profile written** — activate it with `/profile openai`, or give the wizard its own name with `scorpiox-openai-login --name <profile>`.

### The manual way: `scorpiox-env.txt`

Every setting is a `KEY=VALUE` line in a `scorpiox-env.txt` file (see [Configuration and Profiles](scorpiox-env.md) for the full cascade). A minimal working file is three lines:

```
# ~/.claude/scorpiox-env.txt
PROVIDER=openai
OPENAI_BASE_URL=http://localhost:8080
OPENAI_MODEL=Qwen3-32B
```

The keys you are most likely to touch:

| Key | Meaning | Default |
|-----|---------|---------|
| `PROVIDER` | Set to `openai` to activate this backend | — |
| `OPENAI_BASE_URL` | Your server's origin, e.g. `http://gpu-box:8080` (trailing `/v1` optional) | required |
| `OPENAI_API_KEY` | Bearer token; leave empty for local servers | empty |
| `OPENAI_MODEL` | The model id your server serves | `default` |
| `OPENAI_STREAM` | `1` = stream internally for pp/tg speed statistics | `0` |
| `OPENAI_TIMEOUT` | Request timeout in seconds | `1800` |
| `OPENAI_EXTRA_HEADERS` | Comma-separated `Name:value` pairs added to every request | empty |
| `OPENAI_REASONING_EFFORT` | `low`, `medium`, `high`, or `max` for reasoning models | off |
| `OPENAI_CHAT_TEMPLATE_KWARGS` | Raw JSON object forwarded to the server as `chat_template_kwargs` | empty |
| `OPENAI_SYSTEM_PROMPT` | Override the system prompt sent to the model | built-in |

`OPENAI_API_BASE` is accepted as an alias of `OPENAI_BASE_URL`, for configurations copied from other tools.

Environment variables work too, with the same key names — handy for one-off shells:

```
PROVIDER=openai OPENAI_BASE_URL=http://gpu-box:8080 sx
```

### See what your server actually serves

To list the models an endpoint offers, without any configuration:

```
scorpiox-openai-models http://gpu-box:8080
```

It prints a compact JSON list of everything the server reports from `/v1/models` — the same list the login wizard offers you.

---

## Pointing it at real backends

All three major open-source serving engines expose a Chat Completions-compatible HTTP server. Here is how to start each one and what to put in `OPENAI_BASE_URL`.

### llama.cpp

Start the server from a GGUF model:

```
llama-server -hf ggml-org/Qwen3-32B-GGUF \
  --host 127.0.0.1 --port 8080 \
  -c 32768 -ngl 99 \
  --jinja --api-key sk-local-1234
```

| Flag | What it does |
|------|--------------|
| `--host` / `--port` | Listen address. The built-in default port is `9931`, so pinning `--port 8080` keeps your URLs stable. |
| `-c` / `--ctx-size` | Context window in tokens. |
| `-ngl` / `--n-gpu-layers` | Layers to offload to the GPU; `99` puts everything on it. |
| `--jinja` | Use the model's full Jinja chat template (recommended — some tools need it). |
| `--chat-template` / `--chat-template-file` | Override the template if the bundled one is wrong. |
| `--api-key` | Require a bearer token; leave it off for trusted local use. |

Point SCORPIOX CODE at it:

```
OPENAI_BASE_URL=http://127.0.0.1:8080
OPENAI_MODEL=Qwen3-32B          # the name you gave with --alias, or the served model name
OPENAI_API_KEY=sk-local-1234    # only if you passed --api-key
```

### vLLM

Serve a model with `vllm serve`:

```
vllm serve Qwen/Qwen3-32B \
  --host 127.0.0.1 --port 8000 \
  --served-model-name Qwen3-32B \
  --max-model-len 32768 \
  --tensor-parallel-size 2 \
  --api-key sk-vllm-1234
```

| Flag | What it does |
|------|--------------|
| `--host` / `--port` | Listen address; the default port is `8000`. |
| `--served-model-name` | The model id clients see in `/v1/models` — set it to something short and stable. |
| `--max-model-len` | Context window; lower it if you hit GPU memory errors. |
| `--tensor-parallel-size` (or `-tp`) | Shards the model across GPUs. |
| `--chat-template` | Path to a custom chat template file. |
| `--api-key` | Require a bearer token. Note it only protects the `/v1`-style endpoints; put a proxy or firewall in front for anything stricter. |

Point SCORPIOX CODE at it:

```
OPENAI_BASE_URL=http://127.0.0.1:8000
OPENAI_MODEL=Qwen3-32B          # matches --served-model-name
OPENAI_API_KEY=sk-vllm-1234     # only if you passed --api-key
```

### SGLang

Start the HTTP server with `sglang serve`:

```
sglang serve \
  --model-path Qwen/Qwen3-32B \
  --host 127.0.0.1 --port 30000 \
  --served-model-name Qwen3-32B \
  --context-length 32768 \
  --tp-size 2 \
  --mem-fraction-static 0.85 \
  --api-key sk-sglang-1234
```

| Flag | What it does |
|------|--------------|
| `--model-path` (alias `--model`) | Local path or Hugging Face id of the weights. |
| `--host` / `--port` | Listen address; the default port is `30000`, and the default host is loopback only. |
| `--served-model-name` | The model id clients see in `/v1/models`. |
| `--context-length` | Context window in tokens. |
| `--tp-size` | Shards the model across GPUs. |
| `--mem-fraction-static` | Fraction of GPU memory reserved for weights and the KV pool; lower it on out-of-memory errors. |
| `--chat-template` | Built-in template name or path to a template file, for the OpenAI-compatible API. |
| `--api-key` | Require a bearer token. |

Point SCORPIOX CODE at it:

```
OPENAI_BASE_URL=http://127.0.0.1:30000
OPENAI_MODEL=Qwen3-32B          # matches --served-model-name
OPENAI_API_KEY=sk-sglang-1234   # only if you passed --api-key
```

---

## Verifying the connection

Before starting a session, you can prove the whole path works with plain `curl`:

```
curl http://127.0.0.1:8080/v1/models -H "Authorization: Bearer $OPENAI_API_KEY"
```

If that answers, SCORPIOX CODE will too — it uses the same Chat Completions call under the hood. Inside a session, `/config` shows the active provider keys, and the login wizard's live test exercises one real completion end to end.

---

## Tuning for reasoning models

Two keys cover the common reasoning-model cases:

- **`OPENAI_REASONING_EFFORT`** — sends `reasoning_effort` with each request (`low` / `medium` / `high` / `max`). Useful on hosted reasoning endpoints where effort changes both cost and latency.
- **`OPENAI_CHAT_TEMPLATE_KWARGS`** — a raw JSON object forwarded verbatim to the server, for per-template knobs your backend defines (llama.cpp's Jinja templates, for example). Keep it valid JSON, exactly as it should appear after `chat_template_kwargs` in the request body.

---

## Quick reference

```
# ~/.claude/scorpiox-env.txt  — one backend, three lines
PROVIDER=openai
OPENAI_BASE_URL=http://localhost:8080
OPENAI_MODEL=Qwen3-32B
```

```
scorpiox-openai-login              # guided setup: probe, pick model, write profile
scorpiox-openai-models <url>       # list what a server serves
/profile openai                    # activate the profile the wizard wrote
```

That is the whole surface. One provider key, one URL, one model name — and any OpenAI-compatible server in your infrastructure becomes the engine behind SCORPIOX CODE.
