[![加入 Chrome — 免費](https://img.shields.io/badge/⬇_加入_Chrome-免費-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh-TW)

# 🚀 ChatGPT Automation — 為 chatgpt.com 提供批次提示詞與大量圖片生成

> **語言:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · **繁體中文** · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** 是一款 Chrome 擴充功能，能將 [chatgpt.com](https://chatgpt.com) 變成免動手的批次引擎。你不必再逐一貼上提示詞，而是把數十甚至數百則提示詞排入佇列，讓擴充功能自動送出、等過速率限制、擷取每一則回覆，並自動下載結果。它專為大量使用 ChatGPT、又厭倦了整天盯著分頁的寫作者、行銷人員、提示詞工程師與創作者而打造。

👉 **前往 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension) 了解更多並觀看示範**

-----

## ✨ ChatGPT Automation 能做什麼

* **🚀 大規模批次提示詞處理** — 載入一整列提示詞後就可以離開。擴充功能會為清單中的每一則提示詞處理送出、生成與收集。
* **💬 大量文字生成** — 連續執行多則 ChatGPT 文字提示詞，並可在每則之間設定延遲。
* **🧩 素材轉文字（Ingredients-to-Text）** — 為*每一則*提示詞附上參考圖片或元件檔案，讓每次生成都共用相同的上下文。
* **🖼️ 批次文字轉圖片** — 一次執行就把一份描述清單變成裝滿圖片的資料夾。
* **🔄 圖片轉圖片轉換** — 提供來源圖片加上文字提示詞，即可大量編輯、改變風格或放大圖片。
* **⚙️ 完整的控制面板：**
    * **並行提示詞** — 同時平行處理多則提示詞，縮短整體執行時間。
    * **智慧隨機延遲** — 拉開請求間隔，保持在速率限制之下，也更自然。
    * **自動下載** — 不必點按，每筆完成的結果都會存到磁碟。
    * **自動檔名重新命名** — 以自動且可預期的檔名讓輸出井然有序。
    * **儲存至資料夾** — 將每個專案的下載分流到各自命名的子資料夾。
* **🎭 自動附上角色圖片** — 將圖片檔案與提示詞中出現的角色名稱比對，並自動附上。
* **📊 即時佇列儀表板** — 從側邊面板即時追蹤進度、進行中的提示詞與狀態。
* **🔧 一鍵錯誤復原** — 重設卡住或失敗的生成，無須重新啟動整個批次。
* **💳 用量與方案追蹤** — 登入即可一目了然查看你的方案與每日提示詞用量。
* **🌐 七種介面語言** — English, 中文, 한국어, 日本語, Deutsch, Français, and Русский.

-----

## 📥 安裝

### 從 Chrome Web Store 安裝（建議）
1. 在 Chrome Web Store 開啟 [ChatGPT Automation 上架頁面](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh-TW)。
2. 點選 **加入 Chrome**，然後確認。
3. 將擴充功能釘選到工具列，隨時一鍵即可開啟。

適用於任何以 Chromium 為基礎的瀏覽器 — Chrome、Edge、Brave、Arc 與 Opera。

-----

## 📖 快速上手

1. **開啟 ChatGPT。** 前往 [chatgpt.com](https://chatgpt.com) 並確認你已登入。擴充功能只會在 ChatGPT 頁面上啟用。
2. **啟動側邊面板。** 點選工具列上的 ChatGPT Automation 圖示。
3. 在 **控制（Control）** 分頁中**設定你的批次選項**：
   * **並行提示詞（Concurrent Prompts）** — 同時執行幾則。
   * **提示詞延遲（Prompt Delay）** — 兩次送出之間等待多久。
   * **儲存至資料夾（Save to Folder）** — 此專案下載所用的子資料夾。
   * **自動變更檔名（Auto Change File Name）** — 切換自動重新命名。
4. **挑選一種模式** — 文字處理、素材轉文字、文字轉圖片，或圖片轉圖片。
5. **貼上你的提示詞並按下執行。** 接下來就交給佇列。

-----

### 1. 文字處理模式

批次生成書面回覆 — 電子郵件、摘要、描述、腳本。

1. 選擇 **文字處理（Text Processing）**。
2. 在方塊中輸入提示詞，每則之間以**一行空白行**分隔。
3. 或點選 **upload .txt file** 從文字檔匯入提示詞清單。
4. 按下 **執行（Run）**。

**範例：**
```
為一位在示範後就音訊全無的潛在客戶，草擬一封親切的後續追蹤電子郵件。

把這些版本資訊改寫成給非技術使用者看的 3 句話更新日誌。

為一款生產力 Chrome 擴充功能撰寫 5 則簡潔有力的廣告標題。
```

---

### 2. 素材轉文字模式

讓同一組圖片或檔案搭配每一則提示詞一起處理 — 最適合用來描述產品、分析螢幕截圖，或為一系列圖片加上說明文字。

1. 選擇 **素材轉文字（Ingredients to Text）**。
2. 上傳要納入的圖片或元件檔案。
3. 輸入你的提示詞（每則之間空一行）。每則提示詞都會*連同*已上傳的輸入一起執行。
4. 可選擇啟用 **自動加入角色圖片（Auto-add character images）**，附上檔名與提示詞中角色相符的檔案。
5. 在 **設定（Settings）** 中設定 **每則提示詞最多輸入圖片數（Max Input Images per Prompt）**（1–3）。
6. 按下 **執行（Run）**。

---

### 3. 文字轉圖片模式

在單一批次中，由多則描述生成多張圖片。

1. 選擇 **文字轉圖片（Text to Image）**。
2. 每個區塊撰寫一則圖片描述，以空白行分隔。
3. 在設定中挑選你的 **圖片模型（Image Model）**。
4. 按下 **執行（Run）**。

**範例：**
```
一張極簡風格的產品照：大理石檯面上的陶瓷咖啡杯，柔和的晨光。

一幅等距視角插畫：一間溫馨的居家辦公室，有植物與溫潤的木質色調。

一個大膽的扁平化設計 app 圖示：圓角方形中的一枚火箭，漸層背景。
```

---

### 4. 圖片轉圖片模式

以引導用的提示詞轉換一組來源圖片 — 大量改變風格、增強或重新混搭。

1. 選擇 **圖片轉圖片（Image to Image）**。
2. 上傳來源圖片。
3. 輸入你的提示詞（每則之間空一行）。
4. 可選擇啟用 **自動加入角色圖片（Auto-add character images）** 以進行檔名比對。
5. 在 **設定（Settings）** 中設定 **每則提示詞最多輸入圖片數（Max Input Images per Prompt）**（1–10）。
6. 按下 **執行（Run）**。

---

## ⚙️ 設定參考

開啟 **設定（Settings）** 分頁，調整 ChatGPT Automation 的行為。

| 設定 | 控制內容 |
| :--- | :--- |
| **預設模式（Default Mode）** | 啟動面板時開啟哪一種模式。 |
| **每則提示詞輸出數（文字）（Outputs per Prompt (Text)）** | 每則提示詞要生成的文字回覆數量（1–4）。 |
| **每則提示詞輸出數（圖片）（Outputs per Prompt (Image)）** | 每則提示詞的圖片數量（1–50）。 |
| **並行提示詞（Concurrent Prompts）** | 同時執行幾則提示詞（1–6）。 |
| **隨機延遲（Random Delay）** | 開始下一則提示詞前的隨機等待時間。 |
| **文字模型（Text Model）** | ChatGPT 使用哪一個文字模型。 |
| **圖片模型（Image Model）** | 由哪一個模型處理文字轉圖片的生成。 |
| **預設提示詞模式（Default Prompt Mode）** | 新對話（New Chat）或串接（Concat，與下一則提示詞合併）。最後一則提示詞一律使用新對話。 |
| **預設圖片模式（Default Image Mode）** | 新圖片（New Image）或上一張圖片（Last Image，從前一個輸出接續）。 |
| **最多輸入圖片數（素材）（Max Input Images (Ingredients)）** | 素材模式中每則提示詞附上的圖片數（1–3）。 |
| **最多輸入圖片數（圖片轉圖片）（Max Input Images (Image to Image)）** | 圖片轉圖片模式中每則提示詞的來源圖片數（1–10）。 |
| **失敗時最多重試次數（Max Retries on Failure）** | 生成失敗時的重試次數（1–20）。 |
| **自動下載（文字）（Auto Download (Text)）** | 是否自動儲存完成的文字。 |
| **自動下載品質（圖片）（Auto Download Quality (Image)）** | 關閉，或以 1K 品質儲存。 |
| **語言（Language）** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 讓批次更出色的訣竅

1. **從保守開始。** 先用 1 則並行提示詞搭配寬裕的延遲，等你摸清帳號能承受的程度後再往上加。
2. **用延遲擊敗速率限制。** 碰到限制了嗎？先調高 **隨機延遲（Random Delay）**，再考慮降低並行數。
3. **提示詞要具體。** 詳盡的指示能產出更好、更一致的批次 — 含糊的提示詞只會浪費執行次數。
4. **一行空白 = 一則提示詞。** 務必以清楚的空白行分隔提示詞，佇列才能正確解析。
5. **依專案分類整理。** 善用 **儲存至資料夾（Save to Folder）**，讓每個批次落入各自標示的目錄。
6. **以角色名稱命名圖片。** 開啟 **自動加入角色圖片（Auto-add character images）** 時，像 `hero.png` 或 `villain.jpg` 這類檔案會自動附上。
7. **用串接（Concat）串連。** 使用 *串接（Concat）* 模式，把多則提示詞串成單一且層層堆疊的對話。
8. **用上一張圖片串連圖片。** 在圖片轉圖片中，*上一張圖片（Last Image）* 會把每個輸出餵入下一則提示詞。
9. **快速復原。** 若執行停滯，按下 **修正錯誤（Fix Error）**，而不是重新啟動整個佇列。

---

## 🔧 疑難排解

| 問題 | 解決方法 |
| :--- | :--- |
| **擴充功能無法啟用** | 確認你正位於 [chatgpt.com](https://chatgpt.com)，並重新整理頁面（Ctrl/Cmd+R）。 |
| **生成一直失敗** | ChatGPT 可能負載過重。擴充功能會依你的 **最多重試次數（Max Retries）** 設定自動重試；可使用 **修正錯誤（Fix Error）** 手動復原。 |
| **下載沒有儲存** | 在 Chrome 設定中**關閉**「下載每個檔案前先詢問儲存位置」。 |
| **被要求登入** | 在同一個瀏覽器中登入你的 ChatGPT 帳號。 |
| **連線錯誤** | 重新整理 ChatGPT 分頁。若問題持續，停用後再重新啟用擴充功能。 |

---

## ❓ 常見問題

**ChatGPT Automation 是免費的嗎？**
是的 — 可從 Chrome Web Store 免費安裝。最新詳情請見 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)。

**我需要 OpenAI API 金鑰嗎？**
不需要。ChatGPT Automation 直接運作在你平常的 chatgpt.com 工作階段之上 — 不用 API 金鑰，也沒有額外帳單。

**批次處理會讓我的帳號被標記嗎？**
擴充功能使用你自己已登入的工作階段，並加入隨機、近似真人的延遲。請保持在合理範圍內、延遲設得寬裕些，並避免極端的並行數，以維持自然的使用樣態。

**我一次可以排入多少則提示詞？**
擴充功能本身沒有硬性上限 — 你可以載入數百則。實際吞吐量取決於你方案的速率限制以及你設定的延遲。

**它能大量生成圖片嗎？**
可以。用 **文字轉圖片（Text to Image）** 從描述批次生成，或用 **圖片轉圖片（Image to Image）** 大規模轉換既有圖片。

**它能在 Edge、Brave 或 Arc 上運作嗎？**
可以 — 任何支援 Chrome Web Store 擴充功能、以 Chromium 為基礎的瀏覽器都行。

**我的提示詞和圖片會去哪裡？**
一切都留在本機。請見下方 **隱私與資料**。

---

## 🔒 隱私與資料

* **在本機執行。** 所有自動化邏輯都在你的瀏覽器中執行 — 你的提示詞絕不會經過我們的伺服器。
* **不收集內容。** 我們不會儲存或傳輸你的提示詞、圖片或對話記錄。
* **僅限本機的設定。** 偏好設定存放在你瀏覽器的本機儲存空間，並在你的各分頁間同步。

完整隱私詳情公布於 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)。

---

## 📞 支援與連結

* **網站：** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **取得擴充功能：** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh-TW)
* **回報問題：** 使用擴充功能內的「Report a bug」連結。

---

## 📦 版本

目前版本：**0.1.0**

---

## 📜 授權

Copyright © 2026 ChatGPT Automation. 保留一切權利。本軟體為專有軟體；禁止未經授權的複製或再散布。

---

**為大量使用 ChatGPT 的人而打造。前往 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension) 開始自動化。**
