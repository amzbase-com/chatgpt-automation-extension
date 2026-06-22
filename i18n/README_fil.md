[![Idagdag sa Chrome — Libre](https://img.shields.io/badge/⬇_Idagdag_sa_Chrome-Libre-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fil)

# 🚀 ChatGPT Automation — Batch Prompts at Maramihang Paggawa ng Larawan para sa chatgpt.com

> **Mga Wika:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · **Filipino** · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

Ang **ChatGPT Automation** ay isang extension ng Chrome na ginagawang hands-free na batch engine ang [chatgpt.com](https://chatgpt.com). Sa halip na i-paste ang mga prompt nang isa-isa, mag-queue ka ng dose-dosena — o daan-daang — prompt at hayaang isumite ng extension ang mga ito, hintayin ang mga rate limit, kunin ang bawat tugon, at awtomatikong i-download ang mga resulta. Ginawa ito para sa mga manunulat, marketer, prompt engineer, at creator na nagpapatakbo ng ChatGPT nang malawakan at pagod na sa pag-aalaga sa tab.

👉 **Matuto pa at manood ng mga demo sa [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Ang Ginagawa ng ChatGPT Automation

* **🚀 Malawakang pagproseso ng batch prompt** — Mag-load ng queue ng mga prompt at lumayo. Ang extension ang bahala sa pagsumite, paggawa, at pagkolekta para sa bawat prompt sa listahan.
* **💬 Maramihang paggawa ng teksto** — Magpatakbo ng maraming text prompt ng ChatGPT nang sunod-sunod na may nako-configure na pagitan sa bawat isa.
* **🧩 Ingredients-to-Text** — Maglakip ng mga reference na larawan o component file sa *bawat* prompt para magkaroon ng parehong konteksto ang bawat generation.
* **🖼️ Batch text-to-image** — Gawing isang folder ng mga larawan ang isang listahan ng mga paglalarawan sa isang takbo.
* **🔄 Mga transform na Image-to-Image** — Mag-feed ng mga source na larawan kasama ng text prompt para i-edit, baguhin ang estilo, o i-upscale ang mga ito nang maramihan.
* **⚙️ Isang buong control panel:**
    * **Magkakasabay na prompt** — Magproseso ng ilang prompt nang sabay para bawasan ang kabuuang oras ng pagtakbo.
    * **Matalino, randomized na mga delay** — Pagitan-pagitanin ang mga request para manatili sa ilalim ng rate limit at magmukhang natural.
    * **Auto-download** — I-save ang bawat tapos na resulta sa disk nang hindi nagke-click.
    * **Awtomatikong pagpapalit ng pangalan ng file** — Panatilihing maayos ang mga output gamit ang awtomatiko at predictable na pangalan ng file.
    * **Save-to-folder** — Ilagay ang mga download ng bawat proyekto sa sarili nitong pinangalanang subfolder.
* **🎭 Auto-attach ng mga larawan ng karakter** — Itugma ang mga file ng larawan sa mga pangalan ng karakter sa iyong mga prompt at awtomatikong ilakip ang mga ito.
* **📊 Live na dashboard ng queue** — Subaybayan ang progreso, mga aktibong prompt, at status mula sa side panel nang real time.
* **🔧 One-click na pag-recover sa error** — I-reset ang isang naka-stuck o nabigong generation nang hindi nire-restart ang buong batch.
* **💳 Pagsubaybay sa paggamit at plano** — Mag-sign in para makita ang iyong plano at araw-araw na paggamit ng prompt sa isang sulyap.
* **🌐 Pitong wika ng UI** — English, 中文, 한국어, 日本語, Deutsch, Français, at Русский.

-----

## 📥 Pag-install

### Mula sa Chrome Web Store (inirerekomenda)
1. Buksan ang [listing ng ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fil) sa Chrome Web Store.
2. I-click ang **Add to Chrome**, pagkatapos ay kumpirmahin.
3. I-pin ang extension sa iyong toolbar para laging isang click lang ang layo.

Gumagana sa anumang browser na batay sa Chromium — Chrome, Edge, Brave, Arc, at Opera.

-----

## 📖 Mabilisang Simula

1. **Buksan ang ChatGPT.** Pumunta sa [chatgpt.com](https://chatgpt.com) at tiyaking naka-sign in ka. Naka-activate lang ang extension sa mga pahina ng ChatGPT.
2. **Buksan ang side panel.** I-click ang icon ng ChatGPT Automation sa iyong toolbar.
3. **Itakda ang iyong mga opsyon sa batch** sa tab na **Control**:
   * **Magkakasabay na Prompt** — ilan ang tumatakbo nang sabay.
   * **Delay ng Prompt** — gaano katagal maghintay sa pagitan ng mga pagsumite.
   * **Save to Folder** — ang subfolder para sa mga download ng proyektong ito.
   * **Auto Change File Name** — i-toggle ang awtomatikong pagpapalit ng pangalan.
4. **Pumili ng mode** — Text Processing, Ingredients to Text, Text to Image, o Image to Image.
5. **I-paste ang iyong mga prompt at pindutin ang Run.** Mula dito, ang queue na ang bahala.

-----

### 1. Text Processing Mode

Gumawa ng batch ng mga nakasulat na tugon — email, buod, paglalarawan, script.

1. Piliin ang **Text Processing**.
2. Mag-type ng mga prompt sa kahon, na pinaghihiwalay ang bawat isa ng **blangkong linya**.
3. O i-click ang **upload .txt file** para mag-import ng listahan ng prompt mula sa text file.
4. Pindutin ang **Run**.

**Halimbawa:**
```
Gumawa ng magiliw na follow-up na email sa isang lead na tumahimik pagkatapos ng demo.

Gawing 3-pangungusap na changelog para sa mga non-technical na user ang mga release note na ito.

Magsulat ng 5 matatalim na ad headline para sa isang productivity Chrome extension.
```

---

### 2. Ingredients-to-Text Mode

Iproseso ang parehong set ng mga larawan o file kasabay ng bawat prompt — perpekto para sa paglalarawan ng mga produkto, pagsusuri ng mga screenshot, o paggawa ng caption para sa isang serye.

1. Piliin ang **Ingredients to Text**.
2. I-upload ang mga larawan o component file na isasama.
3. Ilagay ang iyong mga prompt (blangkong linya sa pagitan ng bawat isa). Ang bawat prompt ay tumatakbo *kasama* ang mga na-upload na input.
4. Opsyonal na i-enable ang **Auto-add character images** para ilakip ang mga file na ang pangalan ay tumutugma sa mga karakter sa iyong mga prompt.
5. Sa ilalim ng **Settings**, itakda ang **Max Input Images per Prompt** (1–3).
6. Pindutin ang **Run**.

---

### 3. Text-to-Image Mode

Gumawa ng maraming larawan mula sa maraming paglalarawan sa isang batch.

1. Piliin ang **Text to Image**.
2. Magsulat ng isang paglalarawan ng larawan bawat bloke, na pinaghihiwalay ng mga blangkong linya.
3. Piliin ang iyong **Image Model** sa Settings.
4. Pindutin ang **Run**.

**Halimbawa:**
```
Isang minimalist na product photo ng ceramic na coffee mug sa marble na counter, malambot na liwanag ng umaga.

Isang isometric na ilustrasyon ng isang cozy na home office na may mga halaman at mainit na tono ng kahoy.

Isang matapang na flat-design na app icon: isang rocket sa loob ng bilog na parisukat, gradient background.
```

---

### 4. Image-to-Image Mode

Baguhin ang isang set ng mga source na larawan gamit ang isang guiding prompt — baguhin ang estilo, pagandahin, o i-remix nang maramihan.

1. Piliin ang **Image to Image**.
2. I-upload ang mga source na larawan.
3. Ilagay ang iyong mga prompt (blangkong linya sa pagitan ng bawat isa).
4. Opsyonal na i-enable ang **Auto-add character images** para sa pagtutugma batay sa pangalan ng file.
5. Sa ilalim ng **Settings**, itakda ang **Max Input Images per Prompt** (1–10).
6. Pindutin ang **Run**.

---

## ⚙️ Sanggunian sa Settings

Buksan ang tab na **Settings** para i-tune kung paano kumikilos ang ChatGPT Automation.

| Setting | Kung ano ang kontrolado nito |
| :--- | :--- |
| **Default Mode** | Aling mode ang bumubukas kapag inilunsad mo ang panel. |
| **Outputs per Prompt (Text)** | Bilang ng mga text na tugong gagawin kada prompt (1–4). |
| **Outputs per Prompt (Image)** | Bilang ng mga larawan kada prompt (1–50). |
| **Concurrent Prompts** | Ilang prompt ang tumatakbo nang sabay (1–6). |
| **Random Delay** | Randomized na paghihintay bago simulan ang susunod na prompt. |
| **Text Model** | Aling text model ang ginagamit ng ChatGPT. |
| **Image Model** | Aling model ang humahawak sa paggawa ng text-to-image. |
| **Default Prompt Mode** | New Chat o Concat (pagsamahin sa susunod na prompt). Ang huling prompt ay laging gumagamit ng New Chat. |
| **Default Image Mode** | New Image o Last Image (i-chain mula sa nakaraang output). |
| **Max Input Images (Ingredients)** | Mga larawang nakalakip kada prompt sa Ingredients mode (1–3). |
| **Max Input Images (Image to Image)** | Mga source na larawan kada prompt sa Image-to-Image mode (1–10). |
| **Max Retries on Failure** | Mga pagtatangkang ulitin kapag nabigo ang isang generation (1–20). |
| **Auto Download (Text)** | Kung awtomatikong nase-save ang tapos na teksto. |
| **Auto Download Quality (Image)** | Off, o i-save sa 1K na kalidad. |
| **Language** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Mga Tip para sa Mas Magagandang Batch

1. **Magsimula nang konserbatibo.** Magsimula sa 1 concurrent na prompt at maluwag na delay, pagkatapos ay dagdagan kapag nakita mo na kung ano ang kayang tiisin ng iyong account.
2. **Talunin ang rate limit gamit ang mga delay.** Naaabot ang limit? Itaas muna ang **Random Delay** bago bawasan ang concurrency.
3. **Maging tiyak sa mga prompt.** Ang detalyadong tagubilin ay gumagawa ng mas maganda at mas consistent na mga batch — sinasayang ng malabong prompt ang mga takbo.
4. **Isang blangkong linya = isang prompt.** Laging paghiwalayin ang mga prompt gamit ang malinaw na blangkong linya para tama silang ma-parse ng queue.
5. **Ayusin ayon sa proyekto.** Gamitin ang **Save to Folder** para mapunta ang bawat batch sa sarili nitong may-label na direktoryo.
6. **Pangalanan ang mga larawan ayon sa karakter.** Ang mga file tulad ng `hero.png` o `villain.jpg` ay awtomatikong nakakabit kapag naka-on ang **Auto-add character images**.
7. **Mag-chain gamit ang Concat.** Gamitin ang *Concat* mode para isinulid ang mga prompt sa iisang usapan na nagtatayo sa sarili nito.
8. **Mag-chain ng mga larawan gamit ang Last Image.** Sa Image-to-Image, ipinapakain ng *Last Image* ang bawat output sa susunod na prompt.
9. **Mabilis na mag-recover.** Kung huminto ang isang takbo, pindutin ang **Fix Error** sa halip na i-restart ang buong queue.

---

## 🔧 Pag-troubleshoot

| Problema | Solusyon |
| :--- | :--- |
| **Hindi nag-a-activate ang extension** | Kumpirmahin na nasa [chatgpt.com](https://chatgpt.com) ka at i-refresh ang pahina (Ctrl/Cmd+R). |
| **Patuloy na nabibigo ang mga generation** | Maaaring overloaded ang ChatGPT. Awtomatikong nag-re-retry ang extension ayon sa iyong **Max Retries** setting; gamitin ang **Fix Error** para mag-recover nang manu-mano. |
| **Hindi nase-save ang mga download** | I-**off** ang "Ask where to save each file before downloading" sa settings ng Chrome. |
| **Hinihiling na mag-log in** | Mag-sign in sa iyong ChatGPT account sa parehong browser. |
| **Connection error** | I-refresh ang ChatGPT tab. Kung magpatuloy, i-disable at i-enable muli ang extension. |

---

## ❓ Mga Madalas Itanong

**Libre ba ang ChatGPT Automation?**
Oo — i-install ito mula sa Chrome Web Store nang walang bayad. Tingnan ang pinakabagong detalye sa [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Kailangan ko ba ng OpenAI API key?**
Hindi. Direktang gumagana ang ChatGPT Automation sa ibabaw ng iyong normal na session sa chatgpt.com — walang API key, walang dagdag na singil.

**Mafa-flag ba ang account ko dahil sa batching?**
Ginagamit ng extension ang iyong sariling naka-log in na session at nagdaragdag ng randomized, parang-tao na mga delay. Manatili sa makatwirang limit, panatilihing maluwag ang mga delay, at iwasan ang sobrang concurrency para manatiling natural ang paggamit.

**Ilang prompt ang maaari kong i-queue nang sabay?**
Walang matigas na limit sa extension — maaari kang mag-load ng daan-daan. Ang throughput ay nakadepende sa rate limit ng iyong plano at sa mga delay na itinakda mo.

**Makakagawa ba ito ng mga larawan nang maramihan?**
Oo. Gamitin ang **Text to Image** para mag-batch-generate mula sa mga paglalarawan, o ang **Image to Image** para baguhin ang mga umiiral nang larawan nang malawakan.

**Gumagana ba ito sa Edge, Brave, o Arc?**
Oo — sa anumang browser na batay sa Chromium na sumusuporta sa mga extension ng Chrome Web Store.

**Saan napupunta ang aking mga prompt at larawan?**
Lahat ay nananatiling lokal. Tingnan ang **Privacy & Data** sa ibaba.

---

## 🔒 Privacy at Data

* **Tumatakbo nang lokal.** Lahat ng automation logic ay isinasagawa sa iyong browser — hindi kailanman dumadaan ang iyong mga prompt sa aming mga server.
* **Walang pagkolekta ng content.** Hindi namin iniimbak o ipinapadala ang iyong mga prompt, larawan, o kasaysayan ng chat.
* **Lokal-lang na settings.** Ang mga preference ay nasa lokal na storage ng iyong browser at nagsi-sync sa iyong mga tab.

Ang kumpletong detalye ng privacy ay nakalathala sa [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Suporta at mga Link

* **Website:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Kunin ang extension:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fil)
* **Mga ulat ng bug:** Gamitin ang link na "Report a bug" sa loob ng extension.

---

## 📦 Bersyon

Kasalukuyang release: **0.1.0**

---

## 📜 Lisensya

Copyright © 2026 ChatGPT Automation. Lahat ng karapatan ay nakalaan. Ang software na ito ay proprietary; ipinagbabawal ang hindi awtorisadong pagkopya o muling pamamahagi.

---

**Ginawa para sa mga taong nagpapatakbo ng ChatGPT nang malawakan. Simulan ang pag-automate sa [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
