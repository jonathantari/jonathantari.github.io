# Typewriter backlog

## Writing timer / focus session — DONE (redesigned Nov 2026)
Built: a little egg timer in the bottom-right corner, like one sitting on the table.

- Idle: a faint outline (opacity ~.12). Nothing else on screen.
- Running, not hovered: the dial at ~.3 with a soft wedge of ink that creeps back toward 12 o'clock every second (SVG circle with stroke-dasharray, 1 s linear transition). No numbers, no flashing.
- Hover (mouse) or tap (touch): the dial grows to ~72 px; the wedge fades almost out and the time left (m:ss) shows in calm grey in the centre of the dial. Quiet grey text links sit to its left: "5 min / 10 min / 25 min" when idle, "+5 min / end" while running. Move away and it all shrinks back; the numbers disappear.
- End: soft bell, then a heartbeat of about 10 s (`heart()`): six soft lub-dubs, each quieter than the last. A small drop of ink in the dial swells and the ring follows. No glow, no shading (Tari, Dec 25). Meanwhile "timer done" rolls out from behind the dial along the bottom, barely visible, and rolls back as the beat fades. Hovering stops it and shows "done". With reduced motion only the opacity changes. Typing is never interrupted.
- Focus (browser full screen, desktop only) lives in the options panel and on Ctrl/Cmd+Shift+F. Esc leaves full screen only.

Design rules for anything timer-related (keep these when changing it):
- No white panels, cards, popovers or backgrounds around the timer. It is text and a line drawing on the paper, nothing more.
- Colours come from var(--ink) at low opacity and var(--hud) for text, so it works on day and night paper.
- Motion is slow and continuous (grow/shrink ~.45 s, ink creeps per second). No step "swap" blinks, no badges, no counters outside the dial.
- No stats, streaks or history.

Original brief:
A calm way to set a timer for a few minutes and write without distractions. It should feel like a writer's tool, not a productivity app.

- Feel: something like an e-ink display. Quiet, low contrast, no ticking seconds or flashing. Changes in steps (e.g. minutes left) rather than a running countdown.
- Setup: pick a short length (e.g. 5 / 10 / 15 / 25 min) in one or two taps. Nothing to configure beyond that.
- During a session: true full screen, so the browser's own tabs, address bar and the rest of the desktop are gone (browser Fullscreen API). The app's own options keep working as today and appear when you hover over them. The timer sits quietly at the edge, or is hidden until you look for it.
- Notifications: a web page can't silence system notifications. At most, show a one-line hint when a session starts to turn on Focus / Do Not Disturb (macOS, iOS).
- Full screen is a desktop feature. On mobile the timer works the same but there's no full screen (low priority; opening from the home screen already hides most browser bars).
- Ending: a gentle signal, like a soft bell from the machine sounds or a slow fade. Never stops you mid-sentence; you keep typing if you want.
- Keep it simple: no stats, streaks or history.

## Typing feel — DONE (Dec 2026)
- A letter lands `HIT` (64 ms) after its key: letter and click together, then the head steps on. `times[j]` is when letter j lands and can lie in the future; `lineHTML` turns that into an animation delay, so waiting letters are in the text already but not on the paper.
- Nothing prints where the head isn't, and letters never move once printed. At the end of a line (Return, or the machine's own) the keys are dead until the head is back: what you type meanwhile is lost on purpose, to make you pause (Tari, Dec 25). Return still works, for blank lines. Phone keyboards that can't be blocked wait instead.
- Line ends (`wrap`): the bell rings 7 letters before the margin, and the first space after it ends the line. A word under way may run up to 8 letters into the paper's margin; only one longer than that is split at the edge. No word wrap. The .md text is unaffected.
- Lamp off: letters keep a pressed-in edge, lit evenly from above (plain CSS text-shadow, no per-letter work).

## Pages — DONE (Dec 2026)
- Every page is a sheet, kept in this browser as markdown: `tw.sheets` (list) and `tw.sheet.<id>` (text) in localStorage; handles to local .md files in IndexedDB. The old `tw.draft` becomes the first sheet and is left in place.
- The desk ("pages", ⌘/Ctrl+E, swipe right on touch): all sheets laid out as paper, newest first, plus Drive files that aren't here yet. Arrows + Enter, or click. "throw away" can be undone until the desk closes; for a linked sheet it only removes the browser copy, never the file.
- A sheet can be linked to a Drive file or a .md on this computer. The dot by the title shows only for those: it means the file is behind. "save" writes the file, and asks first if something else changed it.
- Blank, unnamed sheets aren't kept.
- Known limit: Safari may clear a site's storage after 7 days without a visit.

## Auto-save
Never lose writing, without having to think about saving. Today the draft is kept in the browser (localStorage) and the file is only written when you press save.

- Where it saves: once a file has been saved or opened (a file handle exists), write changes back to that same .md file automatically after a pause in typing (e.g. a few seconds idle), so the file on disk is always current. Chromium-based browsers only (File System Access API).
- Before a file exists: keep today's browser draft. Don't pop up a save dialog on its own. A first manual save (or "save as") is what links the document to a file and turns auto-save on.
- Where there's no file access (Safari, Firefox, mobile, the preview iframe): the browser draft stays the safety net. No repeated downloads.
- Feel: silent. No toast on every save. The existing dot next to the file name already shows unsaved changes; it just clears itself. Show a small message only if saving fails (permission lost, file moved) and fall back to the draft.
- Permission: the browser may need re-permission to write to a remembered file after a reload. Ask once, on the next manual save, rather than nagging.
- Extras: also save when the tab is hidden or closed (visibilitychange / pagehide).
- Option: an "Auto-save" on/off row in options (default on), no other settings.
- Keep it simple: no version history, no backups folder.

## Performance — keep typing under ~50 ms
- The lamp-lit layers (`#texLit`, `#lit`) are a lamp-sized window moved with `transform`, with their content counter-moved so it stays put. Never animate a mask position or a CSS variable on `:root` per frame: that re-rasterized the SVG paper texture every frame and made each keystroke take ~250 ms on an M2.
- `--gx/--gy/--ex/--ey` (glyph shading) are written only when they change by half a character / 4 px; every span under the lamp restyles when they change.
- The animation loop skips all DOM writes when nothing moved.
- The platen knob is shaded per pixel in JS: its knurl repeats every 2π/40, so 32 phases are rendered once and cached (`kcache`). Never shade it per frame.
- Audio: the synthesized sound set is built only if `sounds.mp3` fails to load (it took ~200 ms on the first keystroke); only the small type-swap sound is synthesized up front.

## Google Drive — MVP DONE (Nov 2026)
- Files live in one Drive folder inside "written" (folder ID hard-coded in index.html). Google Cloud project "Typewriter" (typewriter-515409) under jonathantari.com; OAuth app is Internal, web client origin https://garage.jonathantari.com. Scope: drive.
- Options → Google Drive: connect / disconnect. Save menu: "open from Drive…" (list of .md files, newest first) and "save to Drive" (creates the file in the folder). Ctrl/Cmd+O opens the Drive list once connected (Ctrl/Cmd+Shift+O = local file).
- ⌘O / "open from Drive…" now opens the desk (see Pages), with Drive files among the sheets.
- Typing auto-saves to the browser copy only. "save" on a Drive file pushes it. Before pushing, the file's checksum is compared (not Drive's `version`, which also rises by itself after a save); if another device saved it since it was opened here, a dialog asks: keep Drive's / keep this one.
- Next: open from a pasted Drive link; "Open with" from Drive.

## Later: open Drive sync to friends (option B) + narrower permissions
- Switch scope from full `drive` to `drive.file` (app sees only files it created or the user picked in Google's Picker). Fewer permissions, more control.
- Each user chooses their own folder (Picker); remove the hard-coded folder ID and the jonathantari.com `hd` restriction.
- Make the OAuth app External and publish to production (brand verification only for non-sensitive scopes); add a short privacy-policy page on garage.jonathantari.com.
- Opening files not created in the app goes through the Picker; files made in Typewriter still show in the quiet list. Check how folder access behaves under drive.file when building.

## Feedback — DONE (Nov 2026)
- Notes go to the Google Form "Typewriter feedback" owned by me@jonathantari.com (form 16UKLCdzb9GUhJxFpzgfqkYCpsai7hLmprq8_pBrDUNA; responders: anyone with the link, no email collected). Read them in the form's Responses tab. Fields: Type, Note, From, Context (window size + browser). Entry IDs are in index.html. No email address anywhere in the site.
- The note is a centred modal (Tari asked for this, Nov 25): the page dims and softly blurs behind it and the card fades up. Title "Submit Feedback", one quiet line, three pill tags (idea / bug / other), note, optional name, cancel / send. Cmd/Ctrl+Enter sends; Esc or clicking outside closes. Posts with fetch no-cors, shows "thank you", closes.
- Desktop: "feedback" shows bottom-left on a fresh (empty) page and fades once you type. After that only when the mouse is near the bottom-left corner, or via options → feedback.
- Mobile: no corner link; options → feedback opens the modal near the top (above the keyboard).
- Google emails me@jonathantari.com on every new response (form setting "Get email notifications for new responses"); the email links to the form, it doesn't include the note.

## Title — DONE (Nov 2026)
- The file name sits centred at the top, outside the bar that hides. Fully visible on a fresh page (inviting you to name it), otherwise ~.12 opacity, ~.06 while typing; hover or focus brings it back. Mobile: centred just under the bar.

## Anonymous stats + privacy page — DONE (Nov 2026)
- Umami Cloud (EU), account me@jonathantari.com, website "Typewriter" (garage.jonathantari.com), ID b6e1a65b-8a2c-4193-8ab2-f028ec8f7249. Cookieless; nothing stored on the device for tracking.
- Loads only on garage.jonathantari.com; skipped with Global Privacy Control or Do Not Track. No toggle in options (Tari removed it). People who ask via feedback to be removed get the link garage.jonathantari.com/typewriter/?nostats, which sets Umami's own localStorage "umami.disabled" in that browser (?stats undoes it).
- Auto-tracking is off. One pageview per load with the title forced to "Typewriter" (document.title holds the file name, so it must never be sent). No query string or hash.
- Events: "words" with {words: n} = words added since the last report (positive changes only; loading/opening a file resets the baseline), sent every 3 min and when the tab is hidden. "feedback sent" with no data. Never any text, file names or titles.
- See: visitors, unique visitors (daily), active now ("realtime"), total words in Umami → Events → words.
- privacy.html: short, warm privacy note (content stays on device; what Umami counts; ask via feedback to be removed). Linked from the bottom of options ("What you write stays on your device. privacy"). Update it if anything new is collected.
- Later: a "Wrapped" can be computed entirely in the browser from local data, no new collection needed.
