# Privacy Policy & Data Architecture: Zero Collection Guarantee

*Docs for SCORPIOX CODE @ `6c57b09`. Entity: SCORPIOX, INC.*

This page describes exactly what SCORPIOX, INC products do — and do not do — with your data. It replaces every previous privacy notice in full. The short version: **SCORPIOX CODE collects nothing, ever. SCORPIOX BOT runs wherever you choose, and even its optional networked tiers never train on your data.**

---

## 1. SCORPIOX CODE: Absolute Zero Collection

SCORPIOX CODE is built on a single architectural guarantee: **zero data collection**.

- **100% local filesystem sessions.** Every session lives on your own machine, under a single session folder on local disk. Nothing is uploaded, mirrored, or backed up by us.
- **Zero telemetry.** No usage beacons, no crash reporting, no analytics. We cannot count your active users, inspect your prompts, or access your code — not because we promise not to look, but because there is nothing to look at.
- **Zero cloud dependencies.** SCORPIOX CODE runs entirely against the model providers you configure, with no intermediary account, no phone-home service, and no cloud component we operate.

Because we hold no data about you, there is nothing to breach, nothing to subpoena from us, and nothing to delete on request — the data simply never leaves your hardware.

### Optional, off by default: usage reporting

Two reporting features ship disabled and require deliberate opt-in:

| Feature | Default | What it does when you enable it |
|---------|---------|--------------------------------|
| Token usage tracking | Off | Posts token counts (numbers only, no content) to a usage API after each API call. |
| Session event reporting | Off | Posts conversation messages to a reporting API. Off by default specifically because it transmits conversation content. |

Both are local, explicit, reversible switches. Leave them off and the zero-collection guarantee above is the complete picture.

---

## 2. SCORPIOX BOT: Three Operational Tiers

SCORPIOX BOT gives you three explicit tiers. You choose where it runs; each tier has a different network footprint, and none of them involves training on your data.

### Tier 1 — Default: Self-Hosted (Zero Collection)

The default deployment of SCORPIOX BOT runs entirely on **your own hardware** with **zero data collection**. Prompts, code, and session logs stay on your machine. This tier is functionally identical to SCORPIOX CODE's guarantee: we cannot see it, count it, or store it.

### Tier 2 — Optional: SCORPIO+ Relay (Ephemeral Transport)

SCORPIO+ offers an optional relay for device-to-device transport. The relay is **ephemeral**: traffic passes through it and is gone.

- **Never logged.** The relay does not persist what crosses it.
- **Never inspected.** Relay traffic is opaque transport, not readable content.
- **Never sold.** There is no data asset here — nothing to monetize.

The relay is a transport pipe, not a storage service. Once a message has crossed, it no longer exists on our side.

### Tier 3 — Optional: SCORPIO+ Hosted Cloud Compute (Isolated Execution)

If you want SCORPIOX BOT to run in the cloud, SCORPIO+ Hosted Cloud Compute executes it inside **isolated company sandboxes — solely for execution**. The rules for this tier, without qualification:

- Your code is **never used for model training** — by us, or anyone.
- Session logs are **never inspected** and **never sold**.
- Sandboxes are **wipeable anytime**: you can have your execution environment destroyed on demand.

Execution happens; observation does not. The sandbox exists to run your work, then forget it.

---

## 3. General Standards

Across every SCORPIOX product and property:

- **Zero tracking cookies. Zero ad trackers.** We do not fingerprint, profile, or follow you.
- **No secrets in documentation or support.** We will never ask for API keys, tokens, or credentials.
- **Your data is yours.** Because we collect nothing, deletion requests are moot for local products, and any transient transport data in SCORPIO+ tiers is ephemeral by design.

---

## Questions

Questions about this policy or the architecture behind it: reach SCORPIOX, INC through the contact details on [scorpiox.net](https://scorpiox.net). This page supersedes all prior privacy policy language, including earlier versions describing log data collection and third-party analytics; those practices do not apply to SCORPIOX CODE and SCORPIOX BOT.
