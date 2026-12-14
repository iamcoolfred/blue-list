# Blue List

A calm to-do app built around one question: **what is the one thing today?**

Most to-do apps let you pile up forty open tasks and then quietly make you feel bad about them. Blue List has three layers instead:

1. **The one thing.** A single card at the top. Today's priority, large and centred. Click it to complete it, or swap in something else from the list below.
2. **Today.** Compact rows with a checkbox, an optional time estimate, drag to reorder, arrow keys for touch and keyboard. Completed rows fade out into a "done today" counter with an undo link.
3. **Later.** One always-visible input, "anything on your mind...". Ideas land here with no date and no pressure. They are never counted in progress.

At the end of the day, a button opens a summary card: what got done, what moves to tomorrow, one line of encouragement. The day is archived into a history you can scroll.

## Run it

Open `index.html` in any browser. That is the whole install.

No build step, no framework, no backend, no sign-in, no network requests, no remote fonts. Everything lives in `localStorage` on your own machine, including the archive. It works offline and loads with no flash of an empty screen.

## Notes

- Single file: inline CSS and JS, about 46 KB.
- Responsive from a 390px phone up to a 720px centred column.
- Keyboard: `N` or `/` focuses the add input, `Space` toggles the focused row, `Enter` completes, `Escape` closes.
- Real checkboxes, visible focus rings, `aria-live` on the done counter, honours `prefers-reduced-motion`.
- Palette is white and blue only: `#FFFFFF`, `#F5F8FD`, `#2563EB`, `#1E3A8A`, `#93C5FD`, `#0F172A`, `#64748B`.
- One deviation from the original spec: the time estimate is chosen from a small select on the add row, since the spec never said how a task gets one.

## What was checked

Adding, promoting, completing, undo, the later list, end of day and the archive, plus a refresh in the middle to confirm persistence, all in Chrome from a direct file open. Console clean, no horizontal overflow at 390px.

Not checked by eye: the reduced-motion path. The code and CSS honour the setting, but the emulated setting was not run.
