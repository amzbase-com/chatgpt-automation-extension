[![添加到 Chrome — 免费](https://img.shields.io/badge/⬇_添加到_Chrome-免费-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh)

# 🚀 ChatGPT Automation — chatgpt.com 批量提示词与批量出图工具

> **语言:** [English](../README.md) · **简体中文** · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** 是一款 Chrome 扩展，把 [chatgpt.com](https://chatgpt.com) 变成一台免值守的批量引擎。不必再一条条粘贴提示词——你只需把几十、上百条提示词排进队列，扩展会自动提交、避开限速、抓取每一条回复，并自动下载结果。它为需要规模化使用 ChatGPT 的写作者、营销人、提示词工程师和创作者而生，让你彻底告别守着标签页的日子。

👉 **更多介绍与演示见 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ ChatGPT Automation 能做什么

* **🚀 规模化批量处理提示词** —— 排好队列就能离开，扩展会替队列里的每一条提示词完成提交、生成和收集。
* **💬 批量生成文本** —— 连续运行多条 ChatGPT 文本提示词，每条之间的延迟可自定义。
* **🧩 素材转文本（Ingredients-to-Text）** —— 给*每一条*提示词附带参考图或组件文件，让每次生成共享同一上下文。
* **🖼️ 批量文生图** —— 一次运行就把一串描述变成满满一文件夹的图片。
* **🔄 图生图改写** —— 用源图加文字提示词，批量编辑、改风格或放大图片。
* **⚙️ 完整的控制面板：**
    * **并发提示词** —— 多条提示词并行处理，缩短总耗时。
    * **智能随机延迟** —— 拉开请求间隔，既不触发限速，也更自然。
    * **自动下载** —— 每条结果完成即自动存盘，无需点击。
    * **自动重命名文件** —— 用可预测的文件名让输出井井有条。
    * **保存到文件夹** —— 把每个项目的下载分流到各自命名的子文件夹。
* **🎭 自动匹配角色图片** —— 根据提示词中出现的角色名，自动匹配并附上对应图片文件。
* **📊 实时队列看板** —— 在侧边栏实时跟踪进度、当前任务与状态。
* **🔧 一键错误恢复** —— 卡住或失败时一键重置，无需重跑整个批次。
* **💳 用量与套餐查看** —— 登录后即可查看套餐与每日提示词用量。
* **🌐 七种界面语言** —— English、中文、한국어、日本語、Deutsch、Français、Русский。

-----

## 📥 安装

### 通过 Chrome 应用商店（推荐）
1. 打开 Chrome 应用商店的 [ChatGPT Automation 页面](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh)。
2. 点击 **添加至 Chrome** 并确认。
3. 把扩展固定到工具栏，随时一键可用。

支持所有基于 Chromium 的浏览器——Chrome、Edge、Brave、Arc、Opera。

-----

## 📖 快速上手

1. **打开 ChatGPT。** 访问 [chatgpt.com](https://chatgpt.com) 并确保已登录。扩展只在 ChatGPT 页面上生效。
2. **打开侧边栏。** 点击工具栏里的 ChatGPT Automation 图标。
3. 在 **控制（Control）** 标签里**设置批量参数**：
   * **并发提示词** —— 同时运行几条。
   * **提示词延迟** —— 两次提交之间等待多久。
   * **保存到文件夹** —— 本项目下载所在的子文件夹。
   * **自动重命名** —— 是否开启自动改名。
4. **选择模式** —— 文本处理、素材转文本、文生图、图生图。
5. **粘贴提示词并点击运行。** 接下来交给队列即可。

-----

### 1. 文本处理模式（Text Processing）

批量生成各类文字——邮件、摘要、文案、脚本。

1. 选择 **文本处理**。
2. 在输入框里输入提示词，每条之间空**一行**。
3. 也可点击 **上传 .txt 文件**，从文本文件导入提示词列表。
4. 点击 **运行**。

**示例：**
```
给一位 demo 之后失联的潜在客户写一封友好的跟进邮件。

把下面这段更新日志改写成给非技术用户看的 3 句话版本。

为一款效率类 Chrome 扩展写 5 条有冲击力的广告标题。
```

---

### 2. 素材转文本模式（Ingredients-to-Text）

让同一组图片或文件伴随每一条提示词——非常适合描述产品、分析截图或为系列内容配文。

1. 选择 **素材转文本**。
2. 上传要附带的图片或组件文件。
3. 输入提示词（每条空一行）。每条提示词都会*带着*上传的素材一起运行。
4. 可开启 **自动匹配角色图片**，附上文件名与提示词中角色名相符的文件。
5. 在 **设置** 里调整 **每条提示词最多输入图片数**（1–3）。
6. 点击 **运行**。

---

### 3. 文生图模式（Text-to-Image）

一个批次内，用一串描述生成大量图片。

1. 选择 **文生图**。
2. 每段写一条图片描述，段与段之间空一行。
3. 在设置里挑选 **图片模型**。
4. 点击 **运行**。

**示例：**
```
极简风产品照：大理石台面上的一只陶瓷咖啡杯，柔和的清晨光线。

等距插画风格的温馨家庭办公室，有绿植和暖色木质调。

醒目的扁平化 App 图标：圆角方块里的一枚火箭，渐变背景。
```

---

### 4. 图生图模式（Image-to-Image）

用一条引导提示词批量改写一组源图——改风格、增强或二次创作。

1. 选择 **图生图**。
2. 上传源图。
3. 输入提示词（每条空一行）。
4. 可开启 **自动匹配角色图片** 进行基于文件名的匹配。
5. 在 **设置** 里调整 **每条提示词最多输入图片数**（1–10）。
6. 点击 **运行**。

---

## ⚙️ 设置详解

打开 **设置** 标签，调节 ChatGPT Automation 的行为。

| 设置项 | 作用 |
| :--- | :--- |
| **默认模式** | 打开面板时默认进入的模式。 |
| **每条提示词输出数（文本）** | 每条提示词生成的文本回复数（1–4）。 |
| **每条提示词输出数（图片）** | 每条提示词生成的图片数（1–50）。 |
| **并发提示词** | 同时运行的提示词数量（1–6）。 |
| **随机延迟** | 开始下一条提示词前的随机等待。 |
| **文本模型** | ChatGPT 使用的文本模型。 |
| **图片模型** | 文生图所用的模型。 |
| **默认提示词模式** | 新对话 或 拼接（与下一条合并）。最后一条始终用新对话。 |
| **默认图片模式** | 新图片 或 沿用上一张（从上一次输出继续）。 |
| **最多输入图片（素材模式）** | 素材转文本模式下每条提示词附带的图片数（1–3）。 |
| **最多输入图片（图生图）** | 图生图模式下每条提示词的源图数（1–10）。 |
| **失败最大重试次数** | 生成失败时的重试次数（1–20）。 |
| **自动下载（文本）** | 文本完成后是否自动保存。 |
| **自动下载质量（图片）** | 关闭，或以 1K 质量保存。 |
| **语言** | English、中文、한국어、日本語、Deutsch、Français、Русский。 |

---

## 💡 跑好批量的技巧

1. **从保守值起步。** 先用 1 条并发、较长延迟，观察账号承受度后再逐步加量。
2. **靠延迟对抗限速。** 遇到限速时，先调高 **随机延迟**，再考虑降并发。
3. **提示词要具体。** 指令越详细，批量结果越好越稳定；含糊的提示词只会浪费次数。
4. **一行空行 = 一条提示词。** 始终用清晰的空行分隔，队列才能正确切分。
5. **按项目归档。** 用 **保存到文件夹** 让每个批次落到各自命名的目录。
6. **图片按角色命名。** 形如 `hero.png`、`villain.jpg` 的文件在开启 **自动匹配角色图片** 后会自动附上。
7. **用拼接串联。** *拼接* 模式可把多条提示词串进同一段层层递进的对话。
8. **用沿用上一张串联图片。** 图生图里，*沿用上一张* 会把每次输出喂给下一条提示词。
9. **快速恢复。** 任务卡住时点 **修复错误**，不用重跑整个队列。

---

## 🔧 故障排查

| 问题 | 解决办法 |
| :--- | :--- |
| **扩展不生效** | 确认在 [chatgpt.com](https://chatgpt.com) 上，并刷新页面（Ctrl/Cmd+R）。 |
| **生成一直失败** | ChatGPT 可能过载。扩展会按 **最大重试次数** 自动重试；也可点 **修复错误** 手动恢复。 |
| **下载没保存** | 在 Chrome 设置里**关闭**“下载前询问每个文件的保存位置”。 |
| **提示需要登录** | 在同一浏览器登录你的 ChatGPT 账号。 |
| **连接错误** | 刷新 ChatGPT 标签页；若仍不行，停用再启用扩展。 |

---

## ❓ 常见问题

**ChatGPT Automation 收费吗？**
不收费——可从 Chrome 应用商店免费安装。最新信息见 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)。

**需要 OpenAI API Key 吗？**
不需要。ChatGPT Automation 直接基于你正常的 chatgpt.com 会话工作——无需 API Key，也不产生额外计费。

**批量操作会导致账号被标记吗？**
扩展使用的是你自己已登录的会话，并加入随机、拟人的延迟。只要把延迟设得宽松、不要把并发拉到极端，用量就会显得自然。

**一次能排多少条提示词？**
扩展本身没有硬性上限——上百条都能加载。实际吞吐取决于你套餐的限速和你设置的延迟。

**能批量出图吗？**
能。用 **文生图** 从描述批量生成，或用 **图生图** 批量改写已有图片。

**支持 Edge、Brave、Arc 吗？**
支持——任何能装 Chrome 应用商店扩展的 Chromium 浏览器都行。

**我的提示词和图片去了哪里？**
全部留在本地，详见下方 **隐私与数据**。

---

## 🔒 隐私与数据

* **本地运行。** 所有自动化逻辑都在你的浏览器内执行——提示词不会经过我们的服务器。
* **不收集内容。** 我们不存储、不传输你的提示词、图片或聊天记录。
* **设置仅本地。** 偏好保存在浏览器本地存储，并在你的多个标签页间同步。

完整隐私说明发布于 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)。

---

## 📞 支持与链接

* **官网：** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **获取扩展：** [Chrome 应用商店](https://github.com/amzbase-com/chatgpt-automation-extension?hl=zh)
* **反馈 Bug：** 使用扩展内的“报告问题”链接。

---

## 📦 版本

当前版本：**0.1.0**

---

## 📜 许可

版权所有 © 2026 ChatGPT Automation，保留所有权利。本软件为专有软件，禁止未经授权的复制或再分发。

---

**为规模化使用 ChatGPT 的人而造。前往 [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension) 开始自动化。**
