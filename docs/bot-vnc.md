# Live VNC Desktops in SCORPIOX BOT Chat

Your SCORPIOX CODE agent is building inside a machine somewhere else — a build box in the rack, a workstation across the office — and you want to see the desktop it works in, or reach a machine that lives on the same node. **VNC in SCORPIOX BOT** puts the desktop in a floating window right on the chat page: a live, interactive remote screen (noVNC) that the agent can open for you, or that you attach to a node yourself in Settings. The viewer is bundled with SCORPIOX BOT, so the browser needs no plug-ins and no internet access.

It is deliberately small: a title bar, optional target tabs, the remote screen, and a footer of controls. Nothing is exposed until the agent offers a desktop or you add a machine — and removing the target stops the offer immediately.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** a desktop is offered by the agent (for your session) or added by you (for the node); SCORPIOX BOT lists it as a tab in a floating VNC window on the chat page and streams the live screen through the node — no VNC client to install.

---

## What it is (and what it is not)

- **Live, not a screenshot.** The window shows the current desktop and passes your mouse and keyboard through, so you can actually drive the remote machine.
- **Two sources of targets.** The tab row can hold desktops a **session** exposes itself, and **machines registered on the node** — set up in Settings, independent of any session. Both appear as tabs in the same float.
- **Only for you.** Targets are visible only to the owner of the session or the node's owner — the same node access you already have in the dashboard. Nobody else sees the offer.
- **Addresses never leave the node.** The chat float is given titles and identifiers only; the host and port of a VNC target are resolved on the node itself and are never sent to your browser.
- **Nothing until offered.** Open the float before anything is exposed and you see "No VNC exposed" with a hint on how to get a target. Withdraw the target and the tab disappears.
- **Off by default.** The float is hidden until you switch it on from the chat **··· More** menu; your choice is remembered.

---

## Turning it on

In your SCORPIOX BOT chat, open the **··· More** menu and choose **VNC** ("Live VNC desktop"). The floating window appears — empty at first if nothing has been offered yet.

- **Your choice is remembered.** Close the tab and come back and the float is open or closed exactly as you left it, including its position, size, and maximised state.
- **To hide the menu item entirely:** under **Settings → Chat More Menu → VNC** ("Live VNC desktop the agent exposed"). Switching it off removes **VNC** from the chat ··· More menu.

---

## How a desktop gets offered

### From the agent

Ask the agent in chat to "show me your desktop" (or similar). The agent's built-in **preferred-vnc** skill describes what it must do to offer a desktop: it publishes the target for your session, and SCORPIOX BOT picks it up and shows it as a tab in the float. The agent-side contract — how it records the target and when it withdraws it — lives in that skill; from your side, the only thing you do is look at the chat window and click the tab.

### From Settings: node machines

Some VNC servers exist outside any session — a headless box you administer, a macOS machine running Screen Sharing. You can attach those to a node once, and they then show as the **node** group in the float for every chat on that node.

Open **Settings → Nodes → Node VNC Machines**:

1. Pick the node in the section's node selector.
2. In the add row, enter a **title** (optional), the **host** (resolved on the node — `localhost` works for a machine on the same box), the **port** (default `5900`), and an optional **user hint** (macOS / ARD targets).
3. Click **Add**. Every change in this section is **two-step**: the first click arms the button and turns it into **Confirm (Ns)**; click it again within the countdown to apply. If the countdown expires, or the list changed since you armed it, nothing is changed and you simply arm again.

Each machine in the list has its own row with:

- **Open ↗** — open that machine in the full-page viewer in a new tab.
- **Save** — change its title, user hint, or re-target it by typing host and port again. Two-step, like adding. Because the node never sends addresses back to the browser, a saved row shows titles only; retyping host/port is how you change where it points.
- **Remove** — take the machine off the node. The tab disappears from every chat float on that node. Two-step, like everything else.

---

## The floating window

- **Tabs.** Desktops the session exposes appear first; machines you attached to the node appear after a divider under a small **node** label. A single session target needs no tabs at all. Click a tab to switch; the float reconnects to that target.
- **Move it.** Drag the title bar (mouse or touch). Position and size are remembered.
- **Resize it.** Drag the grip in the lower-right corner.
- **Maximise it.** The **□** button in the title bar toggles the panel to (almost) full-window size; press it again to go back.
- **Reset.** The **Reset** button in the footer restores the default position and size and clears the saved geometry.
- **Status.** The dot and text in the footer tell you at a glance whether you are idle, connecting, connected, or in error.

### Controlling the desktop

| Control | What it does |
|---|---|
| **View only** | Toggles mouse/keyboard pass-through off: you watch the screen without being able to touch it. The button lights up while it is on. |
| **C-A-D** | Sends Ctrl+Alt+Del to the remote machine — for Windows logon screens and locked sessions. Disabled while View only is on. |
| **↻ Reconnect** | Drops and re-establishes the connection to the current target. |
| **↗ Open in new tab** | Opens the current target in the full-page viewer (below) in a new browser tab. |
| **key Credentials** | Enter (or re-enter) the VNC username and password. |

### Credentials

If the target requires a password, the float asks you with a small dialog; macOS Screen Sharing / ARD targets also ask for a username. You can press **key** at any time to change the credentials for the current target. If a live connection is waiting for credentials, submitting them there hands them straight to the connection; otherwise the float reconnects with them.

---

## The full-page viewer

The **↗** button in the float's footer (and the **Open ↗** button in Settings → Node VNC Machines) opens `/vnc_page` — the same desktop, full browser tab, which works well on phones and tablets or when you just want the whole screen.

The viewer page has a title bar with the target's title, a target selector when more than one is offered, the status dot, and the same controls as the float: **Credentials**, **View only**, **C-A-D**, and **Reconnect**. It fetches the same target list as the float, so a target offered or withdrawn while the page is open shows up there too.

---

## Security notes

- The node password protects the routes; mesh nodes additionally require a signed-in user for the live stream.
- VNC credentials you type go to the node and on to the desktop, never stored in the page; the browser only remembers the float's geometry and open/closed state.
- Removing a target in Settings, or the agent withdrawing its offer, stops the stream: the next time the float polls (every few seconds while nothing is connected), the tab is gone.

---

## See also

- [SCORPIOX BOT](scorpiox-bot.md) — the overall remote-control model: nodes, sessions, and node selection.
- [Managing Agent Sessions with scorpiox-tmux](../abaad58/en/scorpiox-tmux.md) — how the sessions whose desktops you are viewing are started and addressed.
- The built-in **preferred-vnc** agent skill — the agent-side contract for offering a desktop from a session.