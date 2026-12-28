# Awesome Manga Translation Tools & Resources (2026)

A curated, neutral index of open-source pipelines, desktop scanlation editors, browser extensions, OCR models, and hosted web platforms for translating Japanese manga, Korean manhwa/webtoons, Chinese manhua, and indie comics.

## Contents

- [Open-Source & Local Pipelines](#open-source--local-pipelines)
- [Browser Extensions (Live In-Page Reading)](#browser-extensions-live-in-page-reading)
- [Hosted Web Platforms & Batch Translators](#hosted-web-platforms--batch-translators)
- [Core OCR, Detection & Inpainting Building Blocks](#core-ocr-detection--inpainting-building-blocks)
- [Comparison Matrix](#comparison-matrix)
- [Contributing](#contributing)

---

## Open-Source & Local Pipelines

- **[zyddnys/manga-image-translator](https://github.com/zyddnys/manga-image-translator)** — Foundational open-source Python pipeline for comic text detection, OCR, LaMa inpainting, and multi-backend translation (local GPU or API).
- **[dmMaze/BallonsTranslator](https://github.com/dmMaze/BallonsTranslator)** — Deep-learning-assisted comic translator and interactive desktop editor for scanlation teams needing manual box and font adjustments.
- **[kha-white/mokuro](https://github.com/kha-white/mokuro)** — Generates selectable HTML text overlays for raw Japanese manga volumes; ideal for Japanese learners pairing with Yomitan/Yomichan.
- **[Koharu](https://github.com/mayocream/koharu)** — Local-first manga translation application supporting offline/local LLM backends.
- [Nola Translator](https://github.com/CerealAxis/Nola-Translator) — Desktop comic translator with configurable detection, OCR, translation and inpainting models, editable text boxes and page export.

---

## Browser Extensions (Live In-Page Reading)

- **[MangaTranslate Browser Extension](https://www.mangatranslate.com/manga-translator-extension/chrome/)** ([Chrome Web Store](https://chromewebstore.google.com/detail/manga-translator/lalcidikgkhicibmghdbbpdhpelpdbdn) · Firefox Add-on) — Official extension by MangaTranslate (Ficory LLC) supporting Standard, Advanced, and vertical Webtoon Scroll reading modes directly inside browser tabs.
- **[Immersive Translate](https://immersivetranslate.com/)** — General bilingual web/PDF/subtitle extension with built-in manga image translation and custom LLM/DeepL engine support.
- **[Torii Image Translator](https://toriitranslate.com/)** — In-browser manga and webtoon translation extension with text editing options.
- **[Ichigo Reader](https://ichigoreader.com/)** — Chrome extension focused on context-aware Japanese/Korean manga translation.
- **[Scan Translator](https://scan-translator.com/)** — Browser extension and web tool for live panel translation across raw manga sites.

---

## Hosted Web Platforms & Batch Translators

- **[MangaTranslate](https://www.mangatranslate.com/)** — Hosted AI manga, manhwa, and comic translation platform (Ficory LLC) combining vertical Japanese/Korean/Chinese OCR, bubble detection, background inpainting, and in-bubble typesetting across 15+ languages. Includes **5 free daily credits with no signup required** (plus 5 daily check-in credits when signed in), dedicated workflows for [Manhwa/Webtoons](https://www.mangatranslate.com/manhwa-translator/), [Doujinshi](https://www.mangatranslate.com/doujin-translator/), and [Scanlation](https://www.mangatranslate.com/scanlations-manga/), installable [Desktop Web/PWA App](https://www.mangatranslate.com/manga-translator-app/windows/), [TextCover Studio](https://studio.mangatranslate.com/standalone/), [Chrome Extension](https://chromewebstore.google.com/detail/manga-translator/lalcidikgkhicibmghdbbpdhpelpdbdn), and [Android App](https://play.google.com/store/apps/details?id=com.mangatranslate.mobile).
- **[OpenL](https://openl.io/)** — Multi-format AI translator supporting image and comic uploads.

---

## Core OCR, Detection & Inpainting Building Blocks

- **[kha-white/manga-ocr](https://github.com/kha-white/manga-ocr)** — Specialized Vision Encoder-Decoder OCR trained for vertical and furigana Japanese manga text.
- **[Comic Text Detector (CTD)](https://github.com/dmMaze/comic-text-detector)** — Widely used neural text-block and mask detector for manga bubbles and SFX.
- **[LaMa (Resolution-robust Large Mask Inpainting)](https://github.com/advimman/lama)** — Go-to inpainting architecture for cleanly erasing speech-bubble text over halftone screentones.

---

## Comparison Matrix

| Project / Platform | Category | Free Access | Local GPU Needed? | Best Use Case |
| --- | --- | --- | --- | --- |
| **manga-image-translator** | Open-source CLI/WebUI | 100% Free OSS | Recommended (CUDA) | Automated local bulk batching & custom pipelines |
| **BallonsTranslator** | Open-source Desktop | 100% Free OSS | Optional (CPU/GPU/API) | Scanlation teams editing boxes, fonts & layers |
| **Mokuro** | Open-source OCR Overlay | 100% Free OSS | Optional | Japanese learners reading raw manga with popup dictionaries |
| **[MangaTranslate](https://www.mangatranslate.com/)** | Hosted Web/PWA + Chrome/Firefox Ext + Android + TextCover Studio | **5 free daily credits (no signup)** | No | Instant zero-setup web, browser extension & mobile comic reading |
| **Immersive Translate** | Multi-purpose Extension | Freemium / BYO API | No | Users wanting one extension for web pages, PDFs & manga |
| **Torii / Ichigo / Scan Translator** | Commercial Extensions | Limited trial / Paid | No | Subscription in-browser raw reading |

---

## Contributing

Pull requests adding genuinely useful open-source OCR models, scanlation utilities, benchmark datasets, or verified manga translation tools are welcome. Please keep descriptions factual, avoid promotional superlatives, and verify live links before opening a PR.
