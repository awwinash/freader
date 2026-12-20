# freader

A minimalist, mobile-first, installable **Progressive Web App (PWA)** that transforms multi-page PDF books into a clean, Kindle-style, uniform-font-size reading experience—100% client-side in your browser.

**Live Demo:** [itsavinashverma.github.io/freader](https://www.google.com/search?q=https%3A%2F%2Fitsavinashverma.github.io%2Ffreader%2F)

---

## Features

- **Kindle-Style Library & Cover Thumbnails**
  - Clean bookshelf home view with a **Continue Reading** card and floating **`+`** import button (plus full-screen drag & drop on desktop).
  - Automatically renders Page 1 of each imported PDF as a cover thumbnail.
  - Edit messy filenames with one tap via the rename button.
  - Preloaded 4-page sample book (*The Quiet Craft of Reading*) to test themes, scroll memory, and dictionary lookups immediately.

- **PDF-to-Article Reflow Engine**
  - Parses PDFs page-by-page with a progress bar and cancel button.
  - Groups text by line coordinates, computes median body font size to detect headings (`h1`/`h2`), detects bullet lists, rejoins hyphenated line breaks, and strips soft hyphens (`\u00AD`) with `hyphens: none` for clean reading.
  - Automatically detects and hides repeated running headers, footers, and page numbers (toggleable).
  - **Inline PDF Images:** Extracts embedded figures and illustrations (≥ 60×45pt, up to 60 per book) and places them between the surrounding paragraphs using their PDF Y-position. Tap any figure to zoom.
  - Extracts embedded PDF Table of Contents outlines and warns cleanly on password-protected or scanned PDFs.
  - **Original Page Preview:** View the exact rendered PDF page inside a modal `<canvas>` (raw PDF buffer cached locally for files ≤ 28 MB).

- **Exact Page & Scroll Memory**
  - Stores books, progress, bookmarks, and cached PDFs privately in **IndexedDB**—your files never leave your device.
  - Automatically saves `currentPage`, exact `scrollOffset`, and `lastReadAt` on scroll, page change, `visibilitychange`, `pagehide`, and `beforeunload`.

- **Built-in English + Hindi Dictionary**
  - **Long-press** any word on mobile (400ms threshold, never blocks scrolling) or **double-click** on desktop—using `caretRangeFromPoint` on live text nodes with zero per-word `<span>` bloat.
  - Prominent **हिंदी अर्थ** card powered by Google Translate GTX with a validated MyMemory fallback (Devanagari & length filtering to block spam entries and auto-evict bad cached entries).
  - English definition, phonetic transcription, part of speech, example sentence (Free Dictionary API with stem fallbacks), and pronunciation audio (`speechSynthesis` fallback).
  - Offline lookup caching (`dict_cache`), manual search + live retry, and **Save Word** bookmarks linked to book title & page number.
  - **Saved Words** tab with live filter and **Export CSV** (UTF-8 BOM `\uFEFF` so Hindi Devanagari opens properly in Excel and Google Sheets).

- **Reading Themes & Typography**
  - **Light**, **Dark**, and **Paper** (matte paper grain texture) themes with dynamic `<meta name="theme-color">` sync and one-tap theme cycling.
  - **Aa Display Sheet:** Font size (`14px`–`28px`), line spacing (`1.35`–`2.1`), typeface (`Lora` Book Serif / `Inter` Sans / `JetBrains Mono`), alignment (`Left`/`Justify`), width (`Narrow`/`Med`/`Wide`), **Copy mode** (re-enables normal text selection), **Keep screen awake** (Screen Wake Lock API), and **Hide running headers & footers**.

- **Smooth Reader Navigation**
  - Continuous 3-page batch rendering with auto-hiding header/footer on scroll and tap-to-toggle.
  - Top reading progress bar, bottom page scrubber, tap-to-jump page modal, and estimated reading time left (~220 wpm).
  - Bookmarks drawer with snippets, embedded TOC, in-book search with highlighted snippets, and `ArrowLeft`/`ArrowRight` keyboard navigation.

---

## Project Structure

```text
freader/
├── index.html          # Complete self-contained app (HTML + CSS + JS)
├── manifest.json       # PWA manifest (standalone, portrait, any + maskable icons)
├── sw.js               # Service worker (caches app shell & fonts; bypasses live APIs)
├── icon-192.png        # 192×192 app icon
├── icon-512.png        # 512×512 splash & high-DPI app icon
└── generate_icons.py   # Optional Python script to regenerate basic icons
```

---

## Deploy & Install as an App

### GitHub Pages
1. Upload `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, and `icon-512.png` directly into the **root** of your repository.
2. Go to **Settings → Pages**, select the `main` branch and `/ (root)` folder, and save.
3. Open your live HTTPS URL in Chrome or Brave on Android.
4. Tap the browser menu (`⋮`) → **Install app** (or tap the **Install** button in the header).

### Netlify Drop
Drag the folder containing all 5 core files directly onto [app.netlify.com/drop](https://www.google.com/search?q=https%3A%2F%2Fapp.netlify.com%2Fdrop).

---

## Tech Stack

- **UI:** HTML5, Tailwind CSS (CDN), custom CSS theme variables, Google Fonts (`Inter`, `Lora`, `JetBrains Mono`, `Noto Sans Devanagari`)
- **PDF Parsing & Rendering:** [PDF.js 3.11.174](https://www.google.com/search?q=https%3A%2F%2Fmozilla.github.io%2Fpdf.js%2F) (client-side)
- **Storage:** IndexedDB (`books`, `pdf_buffers`, `dict_cache`, `vocabulary`) + `localStorage` for theme & typography preferences
- **Offline Support:** Service Worker (`sw.js`)
- **Dictionary APIs:** Google Translate GTX, MyMemory (`en|hi`), Free Dictionary API (`api.dictionaryapi.dev`), Web Speech API

---

## Privacy

**freader** has no backend, no accounts, and no analytics. Every imported PDF, cover thumbnail, inline image, bookmark, and saved word stays entirely inside your browser's local storage. Only word definitions make live HTTPS requests to the public dictionary/translation endpoints when a word isn't already cached offline.

---

## License

MIT — feel free to fork, customize, and self-host.
