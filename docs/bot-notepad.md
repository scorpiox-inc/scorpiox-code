# Private Notepad Synced Across Your Devices

You jot a phone number on your phone, a command to run at your desk, a link you will read tonight. **Notepad** in SCORPIOX BOT is a private notepad tied to your account — one document, shared across every device you are signed in to. Type on your phone, and the same text is there when you open SCORPIOX BOT on your desktop; type on your desktop, and your phone picks it up within seconds, no refresh needed.

It is deliberately small: one big text area, a status dot, and a version number. Every save is atomic — a device never sees a half-written document — and the notepad lives on the SCORPIOX BOT host, so it keeps working even when every one of your agent nodes is offline.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** one private notepad per signed-in account; type on any device and it is on all of them, and only you can see it.

---

## What it is (and what it is not)

- **One document per account.** The notepad belongs to your SCORPIO+ account, not to a machine or a browser. Sign in as yourself on a phone and a laptop and you get the same text on both.
- **Plain text, no formatting.** What you type is what other devices see. There is no rich text, no checklists, no attachments — for files, use the companion Drop shelf in the same chat More menu.
- **Private to you.** The document is visible only to the account that owns it. There is no route that lists whose notepads exist, and no other account can read or enumerate yours.
- **Agents cannot read it.** Your AI agent has no access to your personal notepad. Anything you want the agent to see, paste into the chat instead.

---

## Opening your notepad

- **Full page:** go to `/notepad` on your SCORPIOX BOT host. You get a full-height text area with a footer showing the save status, the character count, and the version.
- **Chat float:** in the chat page, open the **··· More** menu and choose **Notepad**. A draggable window appears over the chat with the same document inside. The float's open/closed state is remembered per browser, so it reopens automatically next time you visit the chat.
- **From the float to the full page:** the ↗ button in the float's title bar opens the full `/notepad` page in a new tab.

The same text, the same autosave, and the same sync — the float and the full page are two windows onto one document.

---

## Autosave, the saved indicator, and the version

You never press Save. The moment you stop typing for a fraction of a second, the page uploads your text on its own.

The footer tells you what is happening:

| Dot | Meaning |
| --- | --- |
| Orange, "typing" / "saving" | You are typing, or your latest edit is being uploaded |
| Green, "saved" | Your latest text is stored and every device is in sync |
| Red, "offline" / "save failed" | The save did not go through — you are offline or the host did not answer. Keep typing; the text stays in the page and the next successful save picks it up |

Next to the status is the **version** (`v0`, `v1`, `v2`, …). It goes up by one with every saved change, and it is how a device knows whether it has the latest text: when the version matches, nothing needs downloading. If two devices ever look out of step, the version numbers tell you which one is behind.

A couple of niceties: the character count updates as you type, and the **Tab** key inserts two spaces instead of jumping out of the text area.

---

## How changes reach your other devices

Open devices keep a live connection to the notepad. When you save on one, the others are told the version went up, and each device that is not currently being typed on pulls the new text and shows it — usually within a second or two.

Your local typing always wins: a device only adopts changes from elsewhere when you are not mid-edit, so another device can never overwrite what you are typing. When you switch back to a tab or window, it also re-checks whether anything changed while it was in the background.

The live stream carries only the version number, never the text itself — a large notepad costs nothing to keep open.

---

## The chat float

The float gives you the notepad without leaving the conversation:

- **Drag it anywhere** by its title bar (mouse or touch). Its position and size are remembered on that browser and restored next visit.
- **Reset** button returns it to its default position and size and forgets the saved geometry.
- **↗** opens the full page in a new tab.
- **x** closes it; the closed state is remembered, and reopening happens from the chat More menu → **Notepad**.
- The footer shows the same status dot, character count, and version as the full page.

Closing the float does not delete anything — the document lives on the host, not in the window.

---

## Limits and privacy

- **Size:** each notepad holds up to 256 KB of text — plenty for notes, snippets, links, and quick drafts. If you try to save more than that, the save is refused; the page shows "save failed" and your text stays in the window.
- **Saving is whole-document:** every save stores the entire text at once. There is no per-line or per-character sync.
- **Who can see it:** only you. The notepad is keyed to your signed-in account; no other account can read it, and the service offers no way to list other accounts' notepads.
- **Not a secret vault:** it is a convenience notepad, not encrypted storage for passwords or other sensitive material.

---

## Turning it off — what you control

- **The float's menu item:** in **Settings → Chat More Menu**, the **Notepad** toggle (`bot_chatmore_notepad`) controls whether the **Notepad** entry appears in the chat More menu. Switch it off if you never want the float.
- **The float itself:** opening or closing the float is your choice each session; nothing is deleted when you close it.
- **The full page** stays available at `/notepad` regardless of the float settings — it is the same document.

### When the operator switches it off

Your operator can disable the notepad for the entire SCORPIOX BOT instance. When it is off, `/notepad` and its endpoints answer "not found" for everyone, the chat More menu entry disappears, and nothing is served from it. If you get a "not found" on `/notepad` and you are sure the feature should be on, that is the first thing to ask your operator about.

---

## Quick recipe: phone to desktop

1. On your phone, open SCORPIOX BOT chat (or go straight to `/notepad`) and type a note. Wait for the green "saved" dot.
2. On your desktop, open `/notepad` (or the chat float) as the same account. The text is already there — or arrives within a couple of seconds if the page was already open.
3. Check the version number if you want to be sure both devices agree: same `vN`, same document.

Edit from either side; the other follows.

---

*Related: the SCORPIOX BOT dashboard and chat pages, and the companion private file shelf (Drop) in the same chat More menu.*