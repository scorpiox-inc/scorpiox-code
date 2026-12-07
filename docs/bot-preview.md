# Live Artifact Preview in SCORPIOX BOT Chat

An agent just rebuilt your thesis PDF, rendered a dashboard as HTML, or generated a chart — and you want to *see* the result without leaving the chat. **Preview** in SCORPIOX BOT puts the file in a floating window on the chat page: PDFs, HTML pages, images and plain text, all updated live while the agent works. The viewer is bundled with SCORPIOX BOT, so the browser needs no plug-ins and no internet access.

It is deliberately small: a title bar, a row of group tabs, a row of file tabs, the document itself, and a footer of controls. Nothing appears until an agent publishes an artifact — and when the artifact is withdrawn, the offer disappears.

Docs for SCORPIOX CODE @ `656a040`.

> **The whole idea in one line:** an agent publishes a file (PDF, HTML, text, image) into your session's preview store; SCORPIOX BOT lists it as tabs in a floating window on the chat page and refreshes it in place whenever the file changes — no download, no separate viewer.

---

## What it is (and what it is not)

- **Live, not a snapshot.** The window always shows the current bytes of the published file. When the agent rebuilds the PDF or regenerates the chart, the preview updates in place.
- **Four kinds, one window.** Each published item is rendered by its own viewer: **PDFs** as a scrolling page canvas, **HTML** as a page, **images** fitted to the window, and **plain text** as scrollable monospace text. Diffs published as `.patch` / `.diff` files are colour-coded with green additions, red deletions and blue hunk headers.
- **Tabs, not one file.** Each group is a topic or project and becomes its own tab row; inside a group, each file is its own tab (a "slot"). Mix kinds freely — a PDF, the `.tex` source as text, and a chart PNG can sit side by side.
- **Safe by default.** HTML is shown in a sandboxed frame with scripts disabled, so a published page can never run code in your browser. Static HTML/CSS is all that renders.
- **Nothing until offered.** The window opens with "Nothing to preview yet" until an agent publishes a file. Remove the artifact and the tab is gone.
- **Off by default.** The float is hidden until you switch it on from the chat **··· More** menu; your choice is remembered.
- **Self-contained.** The PDF renderer is bundled with SCORPIOX BOT and served from the bot-web host — no CDN, no internet access needed by the viewer.

---

## Turning it on

In your SCORPIOX BOT chat, open the **··· More** menu and choose **Preview** ("Live artifact preview float"). The window appears — empty at first, with the message "Nothing to preview yet" and a hint to ask the agent to preview a file.

- **Your choice is remembered.** Close the tab and come back and the float is in the state you left it (open or closed), including its position, size and whether it was maximised.
- **To hide the menu item entirely:** under **Settings → Chat More Menu → Preview**. Switching it off removes **Preview** from the chat ··· More menu.
- **Close it any time** with the **x** in the window's title bar.

---

## The floating window

When the window is open, it is a small panel you can move around the chat page.

- **Move it.** Drag the title bar to position the panel anywhere on the screen (mouse or touch). Your position and size are remembered and restored the next time you open it.
- **Resize it.** Drag the grip in the lower-right corner.
- **Maximise it.** The **□** button in the title bar toggles the panel to (almost) full-window size; press it again to go back.
- **Reset.** The **Reset** button in the footer restores the default position and size and clears the saved geometry.

When there is nothing to preview, the window shrinks to a small card instead of a blank pane, and the resize grip and controls are hidden until real content arrives.

### The tabs: groups and slots

The window has two tab rows:

- **Group tabs** — one tab per group, typically one per topic or project (for example `main`, `thesis`, `dashboard`). The most recently updated group with content is selected automatically.
- **File (slot) tabs** — one tab per published file inside the active group, labelled with the file's title. Click a tab to switch the viewer to that file without reloading anything else.

The footer shows what is active: the file's type, its size, and the time it was last updated. For PDFs it also shows the current page count.

### The footer controls

- **↻ Refresh.** Re-runs the artifact's watch command (if the agent registered one) and reloads the viewer. For a PDF with a build watch — say, `tectonic` on a LaTeX source — this is how you rebuild the document from the chat page. The button dims while the rebuild is running.
- **↗ (Open in new tab).** Opens the currently selected file's raw bytes in its own browser tab — full-page PDF, the HTML page on its own, or the image at full size. The new tab is independent; closing it does not affect the float.

---

## How an agent publishes an artifact

You do not publish anything yourself — you ask, and the agent does the rest. The mechanics are defined by the agent's **`preferred-preview`** skill (a built-in skill in SCORPIOX CODE); see the skills documentation for how built-in skills work. In one sentence: the agent writes a small index inside the current session's preview folder, pointing at the file it wants you to see, and SCORPIOX BOT reads that store and pushes changes to the float live.

A few things that follow from that:

- **Offer, then remove.** Nothing is listed until the agent publishes the file. When you are done, the agent withdraws it and the tab disappears.
- **Point, don't copy.** The preview serves the current bytes of the real file, so rebuilding it in place updates what you see — which is why a PDF updates live while the agent re-runs the build.
- **Rebuilds run on the node, with authority you granted.** A watch command attached to an artifact only rebuilds that artifact (for example a LaTeX compiler); it runs on the node, never in your browser.
- **Tell you what to look for.** A well-behaved agent says which group and title to look for, and that it is available from chat **··· More → Preview**.
- **Diffs.** A published `.patch` / `.diff` file renders colour-coded in the float. For the live working-tree diff of a project, use **··· More → Files** and its **Changes** view instead — that is the code workspace, not the preview float.

---

## Related pages

- [SCORPIOX BOT](scorpiox-bot.md) — the chat surface, node selection and the rest of the dashboard.
- [Drop](bot-drop.md) — the other in-chat tool for handing files between you and the agent.

The sibling float pattern — a live VNC desktop offered from the same chat page — is documented on the SCORPIOX BOT overview (scorpiox-bot.md) and the bot-vnc page.