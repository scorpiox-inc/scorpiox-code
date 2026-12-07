# Privacy Policy & Data Architecture: Zero Collection Guarantee

Most AI coding tools treat your prompts, your code, and your session history as raw material: they phone home, log everything, and quietly feed the results into analytics pipelines. SCORPIOX is built the other way around. This page explains, in full, what each product collects (almost nothing), what it never touches (your code), and the operational tiers available for SCORPIOX BOT.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** SCORPIOX CODE collects nothing at all, and SCORPIOX BOT runs wherever you choose — on your own hardware by default, with two optional SCORPIO+ tiers that never train on your data and never sell it.

---

## SCORPIOX CODE: absolute zero data collection

SCORPIOX CODE is a local tool. Every session lives entirely on your machine:

- **100% local filesystem sessions.** Conversation history, terminal state, and usage statistics are written to session folders on your own disk, under `.scorpiox/`. Nothing leaves the machine unless you configure a provider connection to send a prompt to a model.
- **Zero data collection.** No usage reports, no prompt uploads, no crash beacons.
- **Zero telemetry.** No hidden counters, no "anonymous" identifiers that quietly build a profile.
- **Zero analytics and zero cloud dependencies.** There is no SCORPIOX server between you and your tools.

The practical consequence is important enough to state plainly: **SCORPIOX cannot count your active users, cannot inspect your prompts, and cannot access your code.** Not "we promise not to look" — there is simply nothing to look at. If you want to know what a session did, read the local session files yourself.

Model requests go only where you point them: the provider you configure (or a local engine). SCORPIOX sits between you and that connection; it does not add a second recipient.

---

## SCORPIOX BOT: three operational tiers

SCORPIOX BOT is the self-hosted supervisor that turns any machine running SCORPIOX CODE into a controllable node — a REST API plus a live web dashboard. Because it is built around your hardware, it offers three explicit operational tiers, and you choose how far your setup goes:

### Tier 1 — Default: Self-Hosted (zero collection)

The default. `scorpiox-bot` runs on hardware you own — your laptop, your workstation, your home server — and exposes its API and dashboard on your local network (or over your own reverse proxy, VPN, or mesh, at your discretion).

- All sessions, logs, and state live on your machine.
- Zero data collection, exactly like SCORPIOX CODE.
- Nothing is routed through SCORPIOX infrastructure. If you never enable a relay or a hosted tier, no SCORPIOX server ever sees your traffic.

### Tier 2 — Optional: SCORPIO+ Relay (ephemeral device transport)

If you want to reach your nodes from anywhere without opening inbound ports or running your own relay, you can opt into the SCORPIO+ Relay.

- The relay is **ephemeral, device-to-device transport**: it carries your traffic between your devices and then forgets it.
- Relay traffic is **never logged, never inspected, and never sold**.
- It exists only to move bytes. There is no storage layer, no analytics layer, and no training layer behind it.

### Tier 3 — Optional: SCORPIO+ Hosted Cloud Compute (isolated execution)

If you want compute rather than connectivity — running SCORPIOX CODE agents in the cloud without owning the hardware — SCORPIO+ Hosted Cloud Compute runs your sessions in isolated company sandboxes.

- Sandboxes exist **solely for execution**: they run your sessions and nothing else.
- Customer code and session logs are **never used for model training**.
- They are **never inspected** by us and **never sold**. Ever.
- You can **wipe them anytime** — request deletion and the sandbox contents are destroyed, with no residual copy kept for analytics.

Each tier is opt-in. You can start on Tier 1 and stay there forever; the other two exist for people who need them, not as a funnel.

---

## General standards

These rules apply across every SCORPIOX product and surface:

- **Zero tracking cookies.** No advertising cookies, no fingerprinting cookies, no "useful" cookies that turn out to be tracking.
- **Zero ad trackers.** No third-party ad SDKs, no retargeting pixels, no cross-site tracking scripts.
- **No secrets in telemetry.** Nothing to leak: there is no telemetry pipeline, and API keys and tokens you use stay in your local configuration.
- **Plain language.** This policy describes what the software does, not legal cover. If a behavior ever changes, this page changes first.

---

## Your rights and our position

Because SCORPIOX CODE collects nothing, most data-subject requests are trivially satisfied: the data you are asking about already lives on your disk, and deleting a session deletes it permanently. For SCORPIO+ tiers, you retain control:

| Request | How it is handled |
|---------|-------------------|
| Access | For hosted tiers, you can request the contents of your sandboxes. For self-hosted use, everything is already local. |
| Deletion / erasure | Wipe your hosted sandboxes anytime; deletion is immediate and complete. |
| Objection / restriction | Opt out of optional tiers at any time; Tier 1 requires no opt-out because it collects nothing. |
| Portability | Session state is plain files on your own filesystem. |

If you have questions about this policy, contact SCORPIOX, INC through scorpiox.net.

---

## Summary

| Product | Where your data lives | What SCORPIOX sees |
|---------|----------------------|--------------------|
| SCORPIOX CODE | Your machine, 100% local | Nothing — zero collection by architecture |
| SCORPIOX BOT (Default) | Your hardware | Nothing — zero collection by architecture |
| SCORPIOX BOT (SCORPIO+ Relay, optional) | In transit only | Nothing stored — ephemeral transport, never logged or sold |
| SCORPIOX BOT (SCORPIO+ Hosted Cloud Compute, optional) | Isolated sandboxes | Execution only — never trained on, never inspected, wipeable anytime |

That is the entire architecture. There is no hidden column in this table.

*Effective date: December 7, 2026. This policy supersedes all previous SCORPIOX privacy policy text in its entirety.*