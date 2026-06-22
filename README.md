[![Add to Chrome — Free](https://img.shields.io/badge/⬇_Add_to_Chrome-Free-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=en)

# 🚀 ChatGPT Automation — Batch Prompts & Bulk Image Generation for chatgpt.com

> **Languages:** **English** · [简体中文](i18n/README_zh.md) · [Español](i18n/README_es.md) · [हिन्दी](i18n/README_hi.md) · [Português (Brasil)](i18n/README_pt-BR.md) · [العربية](i18n/README_ar.md) · [Русский](i18n/README_ru.md) · [日本語](i18n/README_ja.md) · [Deutsch](i18n/README_de.md) · [Français](i18n/README_fr.md) · [한국어](i18n/README_ko.md) · [Italiano](i18n/README_it.md) · [Bahasa Indonesia](i18n/README_id.md) · [Türkçe](i18n/README_tr.md) · [Tiếng Việt](i18n/README_vi.md) · [Polski](i18n/README_pl.md) · [Nederlands](i18n/README_nl.md) · [ไทย](i18n/README_th.md) · [繁體中文](i18n/README_zh-TW.md) · [Українська](i18n/README_uk.md) · [Filipino](i18n/README_fil.md) · [Bahasa Melayu](i18n/README_ms.md) · [Română](i18n/README_ro.md) · [Svenska](i18n/README_sv.md) · [Čeština](i18n/README_cs.md) · [Ελληνικά](i18n/README_el.md) · [Magyar](i18n/README_hu.md) · [Dansk](i18n/README_da.md) · [Suomi](i18n/README_fi.md) · [Slovenčina](i18n/README_sk.md) · [Norsk Bokmål](i18n/README_nb.md) · [Hrvatski](i18n/README_hr.md) · [Català](i18n/README_ca.md) · [Kiswahili](i18n/README_sw.md) · [Azərbaycan](i18n/README_az.md) · [Afrikaans](i18n/README_af.md) · [Lietuvių](i18n/README_lt.md) · [Latviešu](i18n/README_lv.md) · [Eesti](i18n/README_et.md) · [isiZulu](i18n/README_zu.md) · [Galego](i18n/README_gl.md) · [Euskara](i18n/README_eu.md) · [Íslenska](i18n/README_is.md) · [Gaeilge](i18n/README_ga.md) · [Cymraeg](i18n/README_cy.md)

**ChatGPT Automation** is a Chrome extension that turns [chatgpt.com](https://chatgpt.com) into a hands-free batch engine. Instead of pasting prompts one at a time, you queue dozens — or hundreds — of prompts and let the extension submit them, wait out the rate limits, capture every response, and download the results automatically. It's built for writers, marketers, prompt engineers, and creators who run ChatGPT at scale and are tired of babysitting the tab.

👉 **Learn more and watch demos at [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ What ChatGPT Automation Does

* **🚀 Batch prompt processing at scale** — Load a queue of prompts and walk away. The extension handles submission, generation, and collection for every prompt in the list.
* **💬 Bulk text generation** — Run many ChatGPT text prompts back-to-back with configurable delays between each one.
* **🧩 Ingredients-to-Text** — Attach reference images or component files to *every* prompt so each generation shares the same context.
* **🖼️ Batch text-to-image** — Turn a list of descriptions into a folder full of images in one run.
* **🔄 Image-to-Image transforms** — Feed source images plus a text prompt to edit, restyle, or upscale them in bulk.
* **⚙️ A full control panel:**
    * **Concurrent prompts** — Process several prompts in parallel to cut total run time.
    * **Smart, randomized delays** — Space out requests to stay under rate limits and look natural.
    * **Auto-download** — Save every finished result to disk without clicking.
    * **Auto file renaming** — Keep outputs tidy with automatic, predictable filenames.
    * **Save-to-folder** — Route each project's downloads into its own named subfolder.
* **🎭 Auto-attach character images** — Match image files to character names found in your prompts and attach them automatically.
* **📊 Live queue dashboard** — Track progress, active prompts, and status from the side panel in real time.
* **🔧 One-click error recovery** — Reset a stuck or failed generation without restarting the whole batch.
* **💳 Usage & plan tracking** — Sign in to see your plan and daily prompt usage at a glance.
* **🌐 Seven UI languages** — English, 中文, 한국어, 日本語, Deutsch, Français, and Русский.

-----

## 📥 Installation

### From the Chrome Web Store (recommended)
1. Open the [ChatGPT Automation listing](https://github.com/amzbase-com/chatgpt-automation-extension?hl=en) on the Chrome Web Store.
2. Click **Add to Chrome**, then confirm.
3. Pin the extension to your toolbar so it's always one click away.

Works in any Chromium-based browser — Chrome, Edge, Brave, Arc, and Opera.

-----

## 📖 Quick Start

1. **Open ChatGPT.** Go to [chatgpt.com](https://chatgpt.com) and make sure you're signed in. The extension only activates on ChatGPT pages.
2. **Launch the side panel.** Click the ChatGPT Automation icon in your toolbar.
3. **Set your batch options** in the **Control** tab:
   * **Concurrent Prompts** — how many run at once.
   * **Prompt Delay** — how long to wait between submissions.
   * **Save to Folder** — the subfolder for this project's downloads.
   * **Auto Change File Name** — toggle automatic renaming.
4. **Pick a mode** — Text Processing, Ingredients to Text, Text to Image, or Image to Image.
5. **Paste your prompts and hit Run.** The queue takes over from here.

-----

### 1. Text Processing Mode

Generate a batch of written responses — emails, summaries, descriptions, scripts.

1. Choose **Text Processing**.
2. Type prompts into the box, separating each one with a **blank line**.
3. Or click **upload .txt file** to import a prompt list from a text file.
4. Press **Run**.

**Example:**
```
Draft a friendly follow-up email to a lead who went quiet after a demo.

Turn these release notes into a 3-sentence changelog for non-technical users.

Write 5 punchy ad headlines for a productivity Chrome extension.
```

---

### 2. Ingredients-to-Text Mode

Process the same set of images or files alongside every prompt — perfect for describing products, analyzing screenshots, or captioning a series.

1. Choose **Ingredients to Text**.
2. Upload the images or component files to include.
3. Enter your prompts (blank line between each). Every prompt runs *with* the uploaded inputs.
4. Optionally enable **Auto-add character images** to attach files whose names match characters in your prompts.
5. Under **Settings**, set **Max Input Images per Prompt** (1–3).
6. Press **Run**.

---

### 3. Text-to-Image Mode

Generate many images from many descriptions in a single batch.

1. Choose **Text to Image**.
2. Write one image description per block, separated by blank lines.
3. Pick your **Image Model** in Settings.
4. Press **Run**.

**Example:**
```
A minimalist product photo of a ceramic coffee mug on a marble counter, soft morning light.

An isometric illustration of a cozy home office with plants and warm wood tones.

A bold flat-design app icon: a rocket inside a rounded square, gradient background.
```

---

### 4. Image-to-Image Mode

Transform a set of source images with a guiding prompt — restyle, enhance, or remix in bulk.

1. Choose **Image to Image**.
2. Upload the source images.
3. Enter your prompts (blank line between each).
4. Optionally enable **Auto-add character images** for filename-based matching.
5. Under **Settings**, set **Max Input Images per Prompt** (1–10).
6. Press **Run**.

---

## ⚙️ Settings Reference

Open the **Settings** tab to tune how ChatGPT Automation behaves.

| Setting | What it controls |
| :--- | :--- |
| **Default Mode** | Which mode opens when you launch the panel. |
| **Outputs per Prompt (Text)** | Number of text responses to generate per prompt (1–4). |
| **Outputs per Prompt (Image)** | Number of images per prompt (1–50). |
| **Concurrent Prompts** | How many prompts run simultaneously (1–6). |
| **Random Delay** | Randomized wait before starting the next prompt. |
| **Text Model** | Which text model ChatGPT uses. |
| **Image Model** | Which model handles text-to-image generation. |
| **Default Prompt Mode** | New Chat or Concat (merge with the next prompt). The final prompt always uses New Chat. |
| **Default Image Mode** | New Image or Last Image (chain from the previous output). |
| **Max Input Images (Ingredients)** | Images attached per prompt in Ingredients mode (1–3). |
| **Max Input Images (Image to Image)** | Source images per prompt in Image-to-Image mode (1–10). |
| **Max Retries on Failure** | Retry attempts when a generation fails (1–20). |
| **Auto Download (Text)** | Whether finished text is saved automatically. |
| **Auto Download Quality (Image)** | Off, or save at 1K quality. |
| **Language** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Tips for Better Batches

1. **Start conservative.** Begin with 1 concurrent prompt and a generous delay, then ramp up once you see what your account tolerates.
2. **Beat rate limits with delays.** Hitting limits? Raise the **Random Delay** before lowering concurrency.
3. **Be specific in prompts.** Detailed instructions produce better, more consistent batches — vague prompts waste runs.
4. **One blank line = one prompt.** Always separate prompts with a clear blank line so the queue parses them correctly.
5. **Organize by project.** Use **Save to Folder** so each batch lands in its own labeled directory.
6. **Name images after characters.** Files like `hero.png` or `villain.jpg` auto-attach when **Auto-add character images** is on.
7. **Chain with Concat.** Use *Concat* mode to thread prompts into a single conversation that builds on itself.
8. **Chain images with Last Image.** In Image-to-Image, *Last Image* feeds each output into the next prompt.
9. **Recover fast.** If a run stalls, hit **Fix Error** instead of restarting the entire queue.

---

## 🔧 Troubleshooting

| Problem | Fix |
| :--- | :--- |
| **Extension won't activate** | Confirm you're on [chatgpt.com](https://chatgpt.com) and refresh the page (Ctrl/Cmd+R). |
| **Generations keep failing** | ChatGPT may be overloaded. The extension auto-retries per your **Max Retries** setting; use **Fix Error** to recover manually. |
| **Downloads aren't saving** | Turn **off** "Ask where to save each file before downloading" in Chrome settings. |
| **Asked to log in** | Sign in to your ChatGPT account in the same browser. |
| **Connection error** | Refresh the ChatGPT tab. If it persists, disable and re-enable the extension. |

---

## ❓ Frequently Asked Questions

**Is ChatGPT Automation free?**
Yes — install it from the Chrome Web Store at no cost. See the latest details at [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Do I need an OpenAI API key?**
No. ChatGPT Automation works directly on top of your normal chatgpt.com session — no API key, no extra billing.

**Will batching get my account flagged?**
The extension uses your own logged-in session and adds randomized, human-like delays. Stay within reasonable limits, keep delays generous, and avoid extreme concurrency to keep usage natural.

**How many prompts can I queue at once?**
There's no hard cap in the extension — you can load hundreds. Throughput depends on your plan's rate limits and the delays you set.

**Can it generate images in bulk?**
Yes. Use **Text to Image** to batch-generate from descriptions, or **Image to Image** to transform existing images at scale.

**Does it work in Edge, Brave, or Arc?**
Yes — any Chromium-based browser that supports Chrome Web Store extensions.

**Where do my prompts and images go?**
Everything stays local. See **Privacy & Data** below.

---

## 🔒 Privacy & Data

* **Runs locally.** All automation logic executes in your browser — your prompts never pass through our servers.
* **No content collection.** We don't store or transmit your prompts, images, or chat history.
* **Local-only settings.** Preferences live in your browser's local storage and sync across your tabs.

Full privacy details are published at [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Support & Links

* **Website:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Get the extension:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=en)
* **Bug reports:** Use the "Report a bug" link inside the extension.

---

## 📦 Version

Current release: **0.1.0**

---

## 📜 License

Copyright © 2026 ChatGPT Automation. All rights reserved. This software is proprietary; unauthorized copying or redistribution is prohibited.

---

**Built for people who run ChatGPT at scale. Start automating at [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
