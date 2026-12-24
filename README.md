# Qadāʾ Counter · عداد القضاء

A private counter for making up missed prayers, in Arabic and English.

**Open it:** https://ahmedamrtawfik1.github.io/qada-counter/

Each prayer is the sky at its own time, from Fajr's first light to ʿIshāʾ's night. One tap logs a prayer, and its sun travels along the horizon as you make them up.

- **Setup** works out how many prayers were missed: from exact dates, from the age of puberty, or from numbers you type in. It accounts for menstruation, postnatal days, Jumuʿah and prayers you kept up.
- **Goal** turns a daily number into an estimated finish date.
- **Verses** about prayer, from a list you can choose from.
- **Offline.** Add it to your home screen and it opens without a connection.

Everything you enter stays in your browser on your device. Use Export to make a backup or move to another device, and Import to bring it back.

The totals are estimates based on what you enter. For a ruling on your own situation, ask a scholar you trust.

## How it is built

The whole app is `index.html`: plain HTML, CSS and JavaScript, no libraries and no build step. `sw.js`, `manifest.webmanifest` and the icons add home-screen install and offline use.

Saved data lives in `localStorage` under `qada_v3`, the same format as earlier versions, so old backups import.

English verse translations are from *The Clear Quran* by Dr. Mustafa Khattab. The typefaces are [Alexandria](https://github.com/Gue3bara/Alexandria) and [Amiri Quran](https://github.com/aliftype/amiri), both under the SIL Open Font License (see `fonts/`).
