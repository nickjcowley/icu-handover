# ICU Handover

Reads the ICCA handover report (exported as "XML file with report data") and shows each patient as a card for a phone, tablet or PC, with a bed map, ICU day and alerts.

**Use it:** https://worcestericu.com/handover (forwards to https://nickjcowley.github.io/icu-handover/)

- Lists current antimicrobials (antivirals and antifungals included) from the drug chart, bolus doses and infusions together, with the route and day number, when the ICCA report exports a "Current antimicrobials:" block (or the earlier "Antimicrobials:" one, which also held finished courses). Older exports without it show as before.
- Runs entirely in the browser. The export is read on the device and never uploaded, and nothing about patients is saved on the device. (Personal notes were removed in v8 Dec 2026a; any notes left by earlier versions are deleted when the page next opens.)
- Works offline: use **Download for offline use** on the start page (or save `index.html`) and open it in Edge or Chrome, for example from the shared drive in Citrix. That copy can remember the handover folder and open the newest export automatically.
- Phones: install it as an app, tap **Worcester** or **Alexandra** to open the latest handover in OneDrive, copy all the text and switch back; it loads from the clipboard (Android automatically, iPhone with one tap) and clears the clipboard.
- Trust PCs: choose the M: drive export folder once and the newest export opens automatically, or drop an export file onto the page.
- Anonymous usage counts go to GoatCounter (nickjc.goatcounter.com, shared with the pre-op tool): visits, new devices, unit button taps and handovers loaded, as fixed labels only, never anything from the export. Tap the version label 5 times, or open with #nocount, to stop counting a device (#count to undo).
- The version label beside the title shows which version you have; copies show a notice when a newer version is published.

Built by NJ Cowley.
