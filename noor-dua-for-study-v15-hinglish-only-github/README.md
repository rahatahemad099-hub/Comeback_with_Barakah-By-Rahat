# Noor — Dua for Study (V15 Hinglish Only)

## GitHub Pages upload
Upload these five files directly into your repository root:
- `index.html`
- `icon.svg`
- `manifest.webmanifest`
- `sw.js`
- `README.md`

No separate artwork image is required. The large artwork was removed earlier; Bismillah remains clearly visible in Arabic with a Roman-script Hinglish meaning.

## Language format
- Arabic dua text is preserved.
- Transliteration is preserved.
- Meanings and explanations are shown in Roman-script Hinglish.
- Devanagari Hindi has been removed throughout the app.
- English meaning paragraphs have also been removed from dua and hadith cards so the explanation shown to the user is Hinglish.
- Hadith paraphrases are clearly labelled as Hinglish summaries/mafhoom, not presented as exact Arabic wording.

## Features preserved
- Dua library with purpose filter, search and favourites.
- Daily Dua.
- Hadith of the Day with no-repeat history stored on the device.
- Hadith library with seen/not-shown status.
- Digital Tasbih.
- Daily intention journal.
- 365-day journey tracker.
- 3D hover effects and responsive styling.
- PWA offline shell.

## Important note about no-repeat Hadiths
The current library contains 8 hadith reminders. The app displays each at most once per device/browser. Once all are shown, it pauses rather than repeating. Add more verified, referenced entries to extend the daily sequence. Browser local storage does not synchronize history across different devices or browsers.

## Publish
1. Extract this ZIP.
2. Upload all five files directly into the root of your GitHub repository, replacing the previous files.
3. Commit the changes.
4. Open Settings → Pages and choose your branch and `/ (root)`.
5. After deployment, refresh with Ctrl+F5. The service-worker cache is versioned for V15.
