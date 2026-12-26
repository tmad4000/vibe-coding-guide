# App standards for people who build with agents

When I open an app, I want to know where I am, what I can do, and whether it worked. When I leave, I want the app to respect my attention.

These are my defaults. Keep a deliberate exception when it helps someone do the job better. Give a coding agent the [review checklist](AGENT-CHECKLIST.md) and a real task to try.

## Start with the moment of use

Write one sentence before choosing the interface. *A person on a call sees two unread messages and needs to check the second without disturbing the first.*

Ask whether an existing view can do that job. A tray item, a phone widget and an inbox can share the same records. Give each surface the actions that fit the moment. Let a prototype retire when another product absorbs its useful behavior. Preserve the user's records, preferences and a route back.

### Example — two ways to read the same queue

| Scan several items | Read one in detail |
| --- | --- |
| ![Three unread messages with separate Open, Got it and Snooze controls](examples/widgets/stack.png) | ![The first of three messages with a full preview, Next and List](examples/widgets/single.png) |
| Default to a short stack when several items need a decision. | Offer **One at a time** when context matters. Remember the choice. |

These screenshots use fictional messages. Here is the behavior I would test.

- **Count the things you can reach.** If the badge says “2 unread,” show both in the stack. When only three fit, offer “Show all 4” for a fourth. Keep the count and rows on the same filter.
- **Keep actions local.** Snoozing the second item should leave the first alone. Bind actions to stable IDs so a new arrival cannot shift a click onto a different message.
- **Separate dismissal from acknowledgement.** An outside click or Escape closes a transient popover. Keep the queue intact. Give the user a way to reopen it.
- **Help without taking focus.** An incoming item should leave typing in the current app. Distinguish a suggestion from a deadline. Let the user mute suggestions.

### Example — a floating control on two displays

Give the panel a grip. Pair a docking symbol with **Snap**. A curved arrow can look like Undo. Offer a keyboard-accessible placement command and a single-click alternative to dragging. See [W3C guidance on dragging](https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html).

1. Compute the destination in the usable area of the display under the pointer. Reserve room for system UI and nearby panels. Try a center line 80% across and a top inset of 15%. Keep a bottom option.
2. Snap **during** the drag. Try capturing within 36 points and releasing beyond 56. The wider release distance prevents jitter. Give immediate visual feedback. Let the user hold Option for precise placement on Mac.
3. Give the panels a stable order. One owns the first position. The next can leave a 12-point gap below it. Keep manual positions until the user snaps again or a screen change puts them out of reach.
4. Test a display to the left and one above the primary display. Unplug one. The grip must stay reachable.

These distances are starting values for a compact desktop widget. Tune them with a real pointer and actual screens.

## Make the current thing obvious

- **Use one name.** Match the name across the launcher, menu, window, settings and notifications. Name the open item first. A useful title is “Chapter 3 · Reading group — Library”. Update it after navigation, refresh, Back and Forward.
- **Share the right preview.** Use a stable item URL and server-rendered title, description and image for public items. Give anonymous crawlers a neutral preview for private content. Check the response before JavaScript runs.
- **Let the main action take the space.** Hide advanced settings until needed. Label two to four mutually exclusive choices directly when they fit. Show an automatic choice and let the user override it.
- **Keep shortcuts complete.** For a Mac menu bar app, also put the controls in the main window or Settings. Include account, permissions, pause, restart and quit where applicable. Show the active environment and a selectable server address with secrets removed.

## Make the easy path accessible

Use a consistent type scale, spacing and a restrained accent. Follow the system appearance, remember explicit Light or Dark choices and preserve intentional art direction. Keep small status marks easy to hit. Pair color with a name or shape.

Try the main task with the keyboard, visible focus, enlarged text and reduced motion. Check narrow phones, desktop and both appearances. Aim for at least 4.5:1 contrast for ordinary text. Return focus to a sensible place when a dialog closes. See [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and the [modal dialog pattern](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/).

## Make state and time trustworthy

Show loading, empty, offline, stale, denied and failure states separately. “Last checked 2h ago” can explain an empty inbox during an outage. Preserve work through a retry. Protect against duplicate submissions. Read saved changes back after a reload.

Use “just now”, “5m ago”, “2h ago” and “3d ago” for recent history. Switch to a date after a week and include the year when it differs. Make the exact time and zone accessible. Show a deadline's actual date and time up front.

## Let the user control background work

Start with explicit intent. Ask for each sensor or account when its benefit is clear. Show what is active, provide a stop control and remember an opt-out after restart. Treat inferred states as guesses the person can correct. Keep raw content out of logs and screenshots by default.

Measure idle CPU, wakeups and network requests. Prefer change notifications where available. Reduce optional work on battery. Test sleep, wake, loss of network and revoked access. A quiet app should stay quiet through a reconnect.

## Leave a way to report and recover

Put **Send feedback** in an ordinary menu or footer. Route it to the right product. Show what will go out and let the person review attachments before sending.

Use one build source for the visible version and machine-readable release info. A small About line can say “v1.8 · updated 2h ago”. Derive the revision time from source control and label deployment time separately. Omit an unknown timestamp. A web app can expose the same public fields at `/version.json`.

Before changing a familiar interaction, save a checkpoint and a private screenshot. After release, check the actual installed or served version and repeat the task. Keep a tested route back. See the [agent checklist](AGENT-CHECKLIST.md) for a review you can paste into a task.

[Back to the Vibe Coding Guide](README.md)
