# HearLink AAC — Pediatric

A small, bilingual Hindi-English augmentative and alternative communication (AAC) web prototype designed to help children express everyday needs, feelings, choices, school messages, play interests, and social messages.

## What is included

- Large, touch-friendly communication buttons and a persistent quick-message row for help, stop, yes/no, toilet, drink, food, pain, break, and getting a trusted adult.
- Topic boards for everyday words, needs, feelings, people, school, play, body/health, social communication, and personal buttons.
- Hindi/English interface toggle with example spoken phrases.
- A message builder with editable starter words/connectors plus ready-made phrases for communication repair, choice, boundaries, extra processing time, social participation, and requesting a different explanation.
- Separate Hindi and English labels and spoken messages for personal buttons, with a fallback if only one language is entered.
- Local saved messages, custom buttons, speech-rate selection, available device voices, and larger text.
- Export/import of a JSON backup for personal buttons and saved messages.
- A basic service worker for offline caching after the first successful load.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a modern browser, or serve the folder with a local static server (recommended for service-worker testing).
3. Allow the browser to use speech synthesis and test the available Hindi and English voices on the target device.
4. Open **Grown-up settings** to add and export personal buttons.

GitHub Pages can host this as a static site from **Settings → Pages → Deploy from a branch → main → /(root)** after the changes have been reviewed and merged.

## Important limitations and safe use

- This is a prototype, not a clinically validated AAC system, medical device, diagnostic tool, or replacement for assessment and support by an AAC/SLP team.
- The child should remain in control of what they communicate. Adults should personalise vocabulary with the child, respect refusals, and never require speech output as proof of communication.
- Ready-made phrases and word combinations are examples, not a grammar engine or a language assessment. Review and personalise messages with the child before use; Hindi forms may need adaptation for the child's preferred dialect, identity, and grammar.
- Speech output depends on browser support and voices installed on the device; pronunciation, language switching, volume, and latency vary by device. Always test on the actual device.
- The app does not call emergency services, contact caregivers, or guarantee audio routing to Bluetooth devices or hearing aids. Keep a reliable, accessible way to reach a trusted adult.
- Emoji are placeholders and may be ambiguous or display differently. Replace them with familiar, culturally appropriate, licensed symbols/photos following the child's preferences and access needs.
- Data is stored in browser local storage on that device. It is not a cloud backup and can be erased by browser settings. Export backups carefully and protect files that may contain personal information.
- No user accounts or remote storage are implemented. Do not add sensitive personal or medical information unless needed.
- The app has not been fully tested across browsers, devices, switch access, screen readers, or clinical settings. Test accessibility and obtain feedback from the child and their caregivers/clinicians before relying on it.

## Files

- `index.html` — app interface, vocabulary, message builder, speech, and local settings.
- `manifest.json` — installable web-app metadata.
- `sw.js` — simple offline cache.

## License

No explicit license is currently provided. Add an appropriate license before redistributing or reusing the code.

## Phase 6 — Personalised board arrangement

- Personal communication buttons can be moved up or down; the chosen order is saved locally and is used on the communication board.
- The pediatric app retains each profile's own custom vocabulary and grid-size settings. Custom-button order is stored within that profile.
- These controls rearrange personal buttons; they do not provide a full drag-and-drop editor for every built-in page or category.

## Verification status

- JavaScript syntax has been checked after the Phase 6 changes, and duplicate HTML element IDs were not found in the current `index.html`.
- GitHub Actions deployment must complete successfully before the update can be considered live.
- Browser/device testing, switch hardware testing, speech testing (especially Hindi), symbol comprehension checks, and AAC user/SLP evaluation remain necessary. This is a prototype and must not be represented as clinically validated.


## Phase 7 — Edit personal communication buttons

- Existing adult personal cards and pediatric custom buttons can now be edited in place from the settings list; edits preserve the existing card/button identity and order.
- The editor is prefilled with the saved labels and spoken message(s), so the user can revise the content instead of deleting and recreating the item.
- Changes remain local to the current browser/profile. This is not yet a full page-navigation or drag-and-drop editor.

