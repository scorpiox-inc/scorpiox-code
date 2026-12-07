# Session Identity Headers

Every request SCORPIOX CODE sends through the OpenAI provider carries two HTTP headers by default: `X-Sx-Session-Id` and `X-Sx-Thread-Id`. They are how your model server or gateway can tell that two requests belong to the same chat session or the same conversation lineage — useful for logging, rate limiting, routing, and cache affinity. If you would rather send nothing at all, you can opt out with a single setting.

Docs for SCORPIOX CODE @ `656a040`.

For the provider itself, see [Using the OpenAI Provider](openai-provider.md). For where settings like this live and how they cascade, see [Configuration and Profiles](scorpiox-env.md). For the overall privacy posture, see the privacy architecture guide.

---

## The one setting that controls everything

One config key, `OPENAI_EXTRA_HEADERS`, fully determines which identity headers go out:

```
# Default (built in):
OPENAI_EXTRA_HEADERS=X-Sx-Session-Id:{session_guid},X-Sx-Thread-Id:{thread_guid}
```

- The value is a comma-separated list of `Name:value` pairs, added to every outgoing OpenAI-compatible request.
- Three placeholders are substituted per request: `{session_guid}`, `{thread_guid}`, and `{session_id}`.
- The setting applies to the **openai provider only**. Other providers (anthropic, grok, opencode, and the rest) have their own identity behavior and are not affected by this key.

You can add your own headers the same way, for example:

```
OPENAI_EXTRA_HEADERS=X-Sx-Session-Id:{session_guid},X-Team-Id:platform-infra
```

---

## Session GUID vs thread GUID

SCORPIOX CODE generates two identifiers when a session starts, and they mean different things:

| Identifier | Scope | What it tells your server |
|---|---|---|
| `{session_guid}` | Per session | A brand-new chat folder is a brand-new session with a brand-new identifier. |
| `{thread_guid}` | Per conversation lineage | A thread survives compaction and `/clear`: the new session inherits the old one's thread identifier, so all requests from one continuous conversation stay grouped. |

Both identifiers are persisted with the session metadata and reloaded when you resume, so the same values follow the conversation across restarts of a resumed session.

This distinction matters when you build dashboards or rate-limit rules:

- Key on the **session** identifier when you want per-chat counters (tokens per chat, requests per chat).
- Key on the **thread** identifier when you want per-conversation lineage — for example, billing or analytics that should keep counting through a compaction or a `/clear` in the middle of a long conversation.

---

## How placeholders resolve

Placeholders are substituted once per request, just before the request leaves your machine:

- `{session_guid}` — the current session's identifier.
- `{thread_guid}` — the current conversation's thread identifier.
- `{session_id}` — the session's internal id.

Edge cases behave deliberately:

- **A placeholder with no value available** (for example a standalone probe call that has no session) causes that whole `Name:value` pair to be dropped — the header is simply omitted and the request proceeds. You never see a literal `{session_guid}` string on the wire.
- **An unknown placeholder** such as `{model}` is left as literal text, so typos are visible rather than silently dropped.
- A pair with no colon, or with an empty value, is skipped.

---

## Opting out: send no identity headers at all

To send nothing, set the key to empty in whichever configuration layer you use:

- **In `scorpiox-env.txt`** (user level `~/.claude/scorpiox-env.txt`, project level `.claude/scorpiox-env.txt`, or a profile file under `scorpiox-env/`):

  ```
  OPENAI_EXTRA_HEADERS=
  ```

- **Via a profile:** put the empty line in the profile file that the `/profile` command activates, and switch to it with `/profile <name>`. Because an empty value is respected rather than ignored, switching profiles cannot let an older, non-empty value bleed through.

- **As an environment variable**, for a one-off shell:

  ```
  OPENAI_EXTRA_HEADERS= scorpiox
  ```

What changes at the provider side: requests arrive with no session or thread headers, so per-session logging, session-keyed rate limits, and cache-affinity routing that depend on those headers stop working. Each request looks anonymous and independent. Nothing else changes — responses, streaming, and token accounting are unaffected.

If you want the default headers back, delete the empty line (falling through to the built-in default) or set the value explicitly:

```
OPENAI_EXTRA_HEADERS=X-Sx-Session-Id:{session_guid},X-Sx-Thread-Id:{thread_guid}
```

---

## Hardening: what the request layer refuses

Extra headers are caller-controlled text going onto the wire, so the request layer applies guard rails:

- **Header injection is rejected.** Any pair whose name or value contains a carriage return or line feed is dropped — you cannot smuggle extra headers into the request through this setting. Names containing spaces or tabs are dropped as well, and empty segments are skipped.
- **Reserved headers cannot be overridden.** `Content-Type` and `Authorization` are set by SCORPIOX CODE itself; a pair that tries to set either one is ignored (a warning is printed), so your configuration can never replace the API key or corrupt the request body encoding.
- **An empty resolved value sends nothing.** When an identity placeholder resolves to empty, the pair is omitted entirely rather than sent half-formed, and the child request process is given the empty override explicitly so a stale value from another configuration layer can never leak back in.

---

## How other providers handle identity

You do not configure identity headers for other providers — each one has its own built-in scheme:

| Provider | Identity headers | How they are produced |
|---|---|---|
| openai | `X-Sx-Session-Id`, `X-Sx-Thread-Id` (via `OPENAI_EXTRA_HEADERS`) | Fully configurable; placeholders resolved per request; can be emptied to opt out. |
| grok | `x-grok-session-id`, `x-grok-conv-id` (plus a matching `prompt_cache_key` in the request body) | Fixed and automatic. A per-session identifier pins requests to a warm prompt KV cache, which is what makes cached prompt tokens cheap on later turns. Not configurable, not opt-out-able. |
| opencode | `x-opencode-session` (plus per-request ids) | Required by the provider's API. Generated automatically, or set your own stable value with `OPENCODE_SESSION_ID`. |

The practical difference: on the openai provider, identity headers are an observability and routing choice you control; on grok and opencode, identity headers are part of how the provider's own service works, so SCORPIOX CODE sets them for you and leaves them alone.

---

## Quick reference

| Item | Value |
|---|---|
| Config key | `OPENAI_EXTRA_HEADERS` |
| Default | `X-Sx-Session-Id:{session_guid},X-Sx-Thread-Id:{thread_guid}` |
| Placeholders | `{session_guid}` `{thread_guid}` `{session_id}` |
| Format | Comma-separated `Name:value` pairs |
| Opt out | Set the key to empty (env file, profile, or environment variable) |
| Scope | openai provider only |
| Rejected | Pairs with CR/LF in name or value; `Content-Type`; `Authorization` |