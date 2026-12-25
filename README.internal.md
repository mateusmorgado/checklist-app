# ChecklistPro: internal notes

The short version is in [README.md](README.md). This file is the long one: every feature, setting and setup detail.

A minimal checklist prompt app. Define checklists in advance, run one on demand and tick items off from the bottom up. Not a todo list or a habit tracker.

Plain React from a CDN in a single `index.html`. No build step.

```
python3 -m http.server 8000   # then open http://localhost:8000
```

Checklists are saved in the browser's `localStorage`.

## What it does

- **Run:** items stack from the bottom up, checkmarks on the right. A ticked item stays where it is, dimmed with a tick, so nothing moves under the finger. Everything sits within reach of the right thumb.
- **Run at a glance (Modern):** ticked items turn green and fade with a line through them; the next open item is filled with the accent colour and tagged NEXT.
- **Unfinished runs:** ticks are saved as you go, for each list separately. Close a run halfway (or the phone reloads the app) and the list's own card on Home shows Continue with the progress for 12 hours; tapping it picks up at the next open item. Ticks follow their items when the list is edited in between. *Start over* (top left of a run) clears the ticks with an Undo, or asks the questions again if the list has any.
- **Next item in sight:** in a long list, ticking an item scrolls the next open one into view if it is hidden. Nothing moves otherwise.
- **Undo:** removing an item or question, deleting a list, starting over and leaving the editor without saving all show a short message with a way back (Undo or Keep editing) for 7 seconds. Saving a new list offers Start.
- **Back button:** the phone's back button or gesture goes one step back inside the app instead of closing it (`Back` and `useBack` in `index.html`; switched off when the app is embedded in another page).
- **Screen changes:** screens slide in slightly, from the right going deeper and from the left coming back. Off under Effects and the system's reduced-motion setting, and in Airplane.
- **Home cards:** each list shows its item and question count; in Modern, edit is a square pencil button. Home puts lists in progress, then the last used or newly made ones, next to the buttons (Settings > Home order: Last used first or As created). Until a list has been started once, a line above the cards says to tap one.
- **Safe delete:** Delete in the editor needs a second tap ("Tap again", disarms after 4 s), and Home then offers Undo.
- **Questions before a run:** simple English questions are asked in the second person ("I go to the sauna" becomes "Do you go to the sauna?"), with the list name and what a Yes adds.
- **Add while running:** the + at the bottom left of a run opens an Add item field just above the buttons. Each item you add goes to the end of the list (the top, when lists grow upward), scrolls into view and is saved to the checklist for next time. Tap + with the field empty to close it.
- **Create:** name first, then the points, one at a time, with the + right next to the field. Tap an item to change its text, details or whether it is required. Drag it by the dots (or press and hold it) to reorder; a swipe scrolls the list. Cues (an Attention tone and/or a Confirmation cue that repeats the item out loud, with the research on a References page) are optional and sit behind the Cues button; new lists start with the choice from Settings.
- **Questions:** yes/no only for now, asked once before a run: "If [I go to the sauna], then add Towel". A Yes adds the linked items. Tap a question to change what it adds; in the list those items say "if I go to the sauna". Number questions and quantity formulas ("5 nights, 7 socks") are parked until the workflow is designed; saved ones still run.
- **List direction** (Settings): lists grow bottom to top by default so the first item and the buttons are close to the thumb, or top to bottom.
- **Style options:** with Airplane selected, Settings offers a cockpit style: Airbus (the original look), Boeing or Embraer. With Modern selected it offers four colour sets: Mint & coral, Electric blue, Cream & mint, Bold red. The cockpit styles are inspired by each maker's display conventions, not copies.
- **Quick list (button on Home):** tap the big microphone and say a list out loud (up to 17 seconds, tap Stop when done). There is no name box: lists are called Quick list, Quick list 2, Quick list 3 and so on. If Google fails, the screen shows its status and message. The function tries `GEMINI_MODEL`, then `gemini-flash-latest`, then `gemini-2.5-flash`. The recording goes to `api/quick.js`, a Vercel function that asks Google Gemini to turn it into a checklist, and the text lands in an editable box. Good for groceries. Limit: 3 per IP per day.
  - **Setup in Vercel:** add the environment variable `GOOGLE_API_KEY` (a Google AI Studio key; optional `GEMINI_MODEL`, default `gemini-2.5-flash`). For a daily limit that holds across servers, connect an Upstash Redis store from the Vercel Marketplace (it adds `KV_REST_API_URL` and `KV_REST_API_TOKEN`). Without a store the limit is kept in memory and is only approximate.
  - Opening `index.html` on its own (no `/api`) shows "Quick list is not available" and you can still type the items.
- **Plain-language points:** the Quick list box (typed or spoken) turns sentences into points: "I need to buy milk, eggs and bread. Also call mum" becomes Milk, Eggs, Bread, Call mum. It splits on lines, bullets, numbers, commas, semicolons, sentence ends and and/then/also (English, Portuguese, Spanish, French, German), drops phrases like "I need to" and "don't forget", removes duplicates and shows the result in the box before saving.
- **Click sound (Modern):** a soft click on every button press; Settings > Click sound turns it off. It is separate from the Attention tone.
- **Website (Settings > Website):** opens the promo site, https://checklist.morgado.tech (repo `checklist-app-website`), in a new tab; change `SITE_URL` in `index.html` if the address moves.
- **Version and What's new (Settings > What's new):** the row shows the version number; tapping it lists every version with its date and what changed, in plain words. Both come from `CHANGELOG` in `index.html`: with every release, add an entry on top (the first entry is the version the app reports).
- **Reset (Settings > Reset app):** *Reset settings* puts the look and sounds back to the standard (Modern, Bold red) and keeps your checklists; *Erase everything* also deletes the checklists, clears the offline copy and service worker and reloads with the four example lists. Both need a second tap to confirm.
- **Modern is always light; click and haptics (Modern and Airplane):** Modern has no dark mode (the Mode row is hidden there). The click, also in Airplane (a crisper cockpit-toggle version), is a quiet, three-part physical switch sound (snap, soft thock, faint release tick), and a short vibration goes with it where the phone supports it (Android; iPhone 17.4+ Safari through a hidden switch); both have their own toggles in Settings.
- **Design-matched icon:** the manifest, home-screen icon, tab icon and bar colour follow the design you install from: yellow check on red (Modern), cyan square check on near-black (Airplane), black square check on light grey (Minimalist). Files: `manifest*.webmanifest`, `icons/`. The installed app on Android shares the browser's saved settings; an iPhone copy starts with its own (default look).
- **Big screens:** the phone-shaped app sits centred with a faint outline (a slightly heavier, still faint ink line in Modern).
- **Report a bug (Settings > Report a bug):** a small form (what happened, optional reply email, a switch for technical details: design, screen size, browser; never the checklists). It posts to FormSubmit, which emails it to the developer; if that fails there is an Open my email app link with the same text. FormSubmit sends a one-time activation email to the receiving address on the very first submission, so the owner must click it once before reports are delivered.
- **Easter egg (Modern):** tap the sparkle or the check sticker on Home and it spins like a disk, then coasts to a stop; tap again while it spins to speed it up. Off under Effects: Reduced and the system's reduced-motion setting.
- **Link preview:** sharing the link in WhatsApp, Telegram, iMessage or Slack shows a Modern-style card (`og-image.png`, 1200 x 630, bold red with the yellow checkbox logo) through Open Graph tags in `index.html`. The tags use the absolute address `https://checklist-app-topaz-six.vercel.app`; change it there if the app gets another domain. WhatsApp caches previews, so an old link may keep showing nothing for a while.
- **Editor on phones:** the app is sized to the visible screen, so the keyboard no longer covers Cancel, Save or + (viewport `interactive-widget=resizes-content`, plus a visual-viewport fallback). On short screens hints and spacing shrink, and below 380 px tall the Delete / + Question / Cues row waits until the keyboard closes. A new item scrolls into view with a short pop and ring. Delete, + Question and Cues share one row. Cancel is on the left and Save on the right; on the Questions page, + Question is on the left and Back on the right. The keyboard opens by itself only while a list is still empty.
- **Settings rows:** on/off settings are switches and the others show all their options (Colours as swatches), so nothing has to be tapped through. Groups: Design, Lists, Sound and feel, More. Every row has a small icon in Airplane and Modern; Minimalist keeps plain words. Effects is hidden in Airplane, which never moves.
- **Full screen:** once installed, the app opens full screen (`display: fullscreen` in the manifest, falling back to standalone). Reinstall it once to pick up the change on a phone that already has it. The app icon is a yellow check on red.
- **Phone-shaped on big screens:** the app never grows beyond an iPad mini (768 x 1024) and stays centred.
- **Install:** Settings has an Install app button at the top and Home shows a dismissible card under the logo (it comes back after 5 days). Both open an install pop-up that explains it is a web app (no app store, works offline, opens full screen, updates itself) and shows how to add it on Android, iPhone/iPad/Mac and Windows, with the visitor's own system first and marked "This device". Its Install app button runs the browser's install prompt when there is one (the browser offers it once; after it was used or dismissed, the button points to the steps instead); in Modern the button, the Settings row and the card button wiggle and pulse to catch the eye (still under Effects: Reduced and the system's reduced-motion setting). It is a PWA: `manifest.webmanifest`, `sw.js` and the icons make it installable and available offline once loaded.
- **Icons and fun:** buttons carry small icons in Airplane and Modern (Minimalist keeps plain words). Modern adds two floating stickers on Home (a sparkle and a chunky checkmark), a pop when you tick an item, moving stripes in the progress bar and confetti shot up from the bottom when a list is finished (random launch points, heights and spins, falling back under gravity); all of it stops under Effects: Reduced or the system's reduced-motion setting.
- **Screen stays on during a run:** while a checklist is open the app holds a Screen Wake Lock, so the phone does not dim or lock itself; it is taken again when you come back to the app and let go when the run closes. Works in Chrome/Android and Safari on iOS 16.4+ (installed on the home screen it needs iOS 18.4+); older browsers lock as usual.
- **Progress bar:** a bar fills smoothly as items are ticked during a run (Settings > Progress bar to turn it off).
- **Manifesto:** the link under the logo explains where checklists come from (pilots, then doctors) and why they help.
- **Cues:** Attention tone and Confirmation cue can be toggled from Settings (default for new lists) and per checklist while editing (Cues button).
- **Required items:** a run can be finished once the required items are ticked.

- **Three designs** (Settings): *Minimalist* (plain white, system font, nothing extra), *Airplane* (always-dark glass cockpit, B612 fonts) and *Modern* (neobrutalism with grain, Bricolage Grotesque + Space Grotesk). Modern in Bold red is what a first-time visitor sees; switching to Modern from another design makes the Colours row wiggle once and keep a dashed outline until it is tapped. Each has its own typeface and logo treatment. Mode (system/light/dark, Minimalist only) and Effects (on/off) are also in Settings.
- **Attention tone options** (Settings > Attention tone): Tick, Heart monitor, Cabin hum, Sonar, Metronome and Alarm, with a 3 s preview and a low/medium/high volume that is a hard cap. The soundscapes play while a checklist with Attention tone on is open; the run has a Sound off button, and everything stops when you leave or the tab is hidden.
- **Parked:** the AI Quick list is switched off (`QUICK_LIST_ENABLED = false`; draft in `wip/quick/`), as are the other drafts in `wip/`.

## Reference

The conversation this project was built in, to go back to when picking the work up again:
https://claude.ai/share/97cbc056-6bb6-4524-96e8-3218395231b4

## Ideas for issues

- **Voice repetition:** read each item aloud (text to speech) and let the user answer by voice or tap, like a challenge-and-response checklist. Useful when hands are busy.
- **Advanced checklists and logging:** a checklist item could ask for a value when it is ticked: a yes/no, a number or a short text, and that value is logged. Examples: checking your mood (a number from 1 to 5 plus a note), or a "clean socks" count that goes down each trip, so the next packing list brings fewer.
