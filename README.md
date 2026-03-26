# 📄 PDF Last Page Replacer

> **100% vibe coded.** No frameworks. No build steps. No regrets.

A simple, single-file browser tool that lets you remove any page from a PDF and replace it with an image - with a live style studio to make it blend in seamlessly.

---

## 🤔 Why I Built This

I had to sign an internal company PDF. The signature page was the last page, so I printed just that page, signed it, and scanned it back as an image. Now I needed to rebuild the full PDF - 14 original pages + the scanned signed page - as one document.

The obvious move was to use an online PDF tool. But it's an **internal file**. I had no idea what those online tools do with your uploads, whether they store them, log them, or sell them to someone. Not a risk worth taking with company documents.

So instead of trusting a random website with a sensitive file, I vibe coded a tool in an afternoon that does the whole thing **locally in the browser**. Your files never leave your machine. No uploads. No servers. No wondering what happened to your document.

> *Built out of mild paranoia and an urgent need to submit a signed PDF before EOD.*

---

## ✨ Features

- **Upload & replace** - remove any page from a PDF and swap it with an image (PNG, JPG, WEBP)
- **Style Studio** - tune the new page to match the rest of the PDF:
  - ⚡ Auto-detect background colour from the PDF
  - 4 fit modes: Fit, Fill, Stretch, Center
  - Padding, Brightness & Contrast sliders
- **Live side-by-side preview** - see before/after in real time before generating
- **100% client-side** - nothing is uploaded anywhere. Your files never leave your browser.
- **Single HTML file** - open it and it just works

---

## 🚀 Usage

1. Open `index.html` in any modern browser
2. Upload your PDF
3. Upload your replacement image
4. Select which page to replace (defaults to the last page)
5. Use the Style Studio to match the look and feel
6. Hit **⚡ Generate PDF** and download the result

No installation. No server. No login.

---

## 🛠️ How It Works

Built with two CDN libraries dropped straight into a single HTML file:

| Library | Purpose |
|---|---|
| [pdf-lib](https://pdf-lib.js.org/) | Remove pages, embed images, build the final PDF |
| [PDF.js](https://mozilla.github.io/pdf.js/) | Render PDF pages to canvas for live preview |

The Style Studio composites your image onto a canvas (with background fill, fit mode, padding, brightness and contrast applied), exports it as a high-res PNG, then embeds that into the PDF at the exact page dimensions - so the new page is pixel-perfect and consistent with the rest of the document.

---

## 📁 Project Structure

```
index.html   ← the entire app, in one file
README.md    ← you are here
```

That's it. That's the project.

---

## 💻 Tech Stack

- **HTML / CSS / Vanilla JS** - no framework, no bundler, no TypeScript
- **pdf-lib** - PDF manipulation in the browser
- **PDF.js** - PDF rendering for preview
- **Canvas API** - image compositing and style processing

---

## 🎨 Vibe

Dark theme. Monospace font. Lime green accents. Built to feel like a tool you'd actually want to use.

> *"Make it work, make it look good, ship the single HTML file."*

---

## ⚠️ Limitations

- Very large PDFs (100MB+) may be slow depending on your machine
- Encrypted/password-protected PDFs are not supported
- Image compositing uses the Canvas API - `canvas.filter` (brightness/contrast) may not apply in some older browsers

---

## 📜 License

Do whatever you want with it. It's vibes all the way down.

---

*Developed by [Claude](https://claude.ai) and someone with trust issues with online tools.*