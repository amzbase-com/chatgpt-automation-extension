[![Lägg till i Chrome — Gratis](https://img.shields.io/badge/⬇_Lägg_till_i_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=sv)

# 🚀 ChatGPT Automation — Batchprompter & massbildgenerering för chatgpt.com

> **Språk:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · **Svenska** · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** är ett Chrome-tillägg som förvandlar [chatgpt.com](https://chatgpt.com) till en handsfree-batchmotor. Istället för att klistra in prompter en i taget köar du dussintals — eller hundratals — prompter och låter tillägget skicka dem, vänta ut hastighetsgränserna, fånga varje svar och ladda ner resultaten automatiskt. Det är byggt för skribenter, marknadsförare, promptingenjörer och kreatörer som kör ChatGPT i stor skala och är trötta på att passa fliken.

👉 **Läs mer och se demos på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Vad ChatGPT Automation gör

* **🚀 Batchbearbetning av prompter i stor skala** — Ladda en kö med prompter och gå därifrån. Tillägget sköter inskickning, generering och insamling för varje prompt i listan.
* **💬 Masstextgenerering** — Kör många ChatGPT-textprompter i rad med konfigurerbara fördröjningar mellan varje.
* **🧩 Ingredienser till text** — Bifoga referensbilder eller komponentfiler till *varje* prompt så att varje generering delar samma kontext.
* **🖼️ Batch text-till-bild** — Förvandla en lista med beskrivningar till en mapp full av bilder i en enda körning.
* **🔄 Bild-till-bild-omvandlingar** — Mata in källbilder plus en textprompt för att redigera, stila om eller skala upp dem i bulk.
* **⚙️ En fullständig kontrollpanel:**
    * **Samtidiga prompter** — Bearbeta flera prompter parallellt för att korta den totala körtiden.
    * **Smarta, slumpmässiga fördröjningar** — Sprid ut förfrågningar för att hålla dig under hastighetsgränserna och se naturlig ut.
    * **Automatisk nedladdning** — Spara varje färdigt resultat till disk utan att klicka.
    * **Automatisk filnamnsändring** — Håll utdata prydliga med automatiska, förutsägbara filnamn.
    * **Spara till mapp** — Dirigera varje projekts nedladdningar till sin egen namngivna undermapp.
* **🎭 Bifoga karaktärsbilder automatiskt** — Matcha bildfiler mot karaktärsnamn i dina prompter och bifoga dem automatiskt.
* **📊 Live-instrumentpanel för kön** — Följ förlopp, aktiva prompter och status från sidopanelen i realtid.
* **🔧 Felåterställning med ett klick** — Återställ en fastnad eller misslyckad generering utan att starta om hela batchen.
* **💳 Spårning av användning & plan** — Logga in för att se din plan och din dagliga promptanvändning med en blick.
* **🌐 Sju gränssnittsspråk** — English, 中文, 한국어, 日本語, Deutsch, Français och Русский.

-----

## 📥 Installation

### Från Chrome Web Store (rekommenderas)
1. Öppna [ChatGPT Automation-listningen](https://github.com/amzbase-com/chatgpt-automation-extension?hl=sv) i Chrome Web Store.
2. Klicka på **Lägg till i Chrome** och bekräfta.
3. Fäst tillägget i verktygsfältet så att det alltid är ett klick bort.

Fungerar i alla Chromium-baserade webbläsare — Chrome, Edge, Brave, Arc och Opera.

-----

## 📖 Snabbstart

1. **Öppna ChatGPT.** Gå till [chatgpt.com](https://chatgpt.com) och se till att du är inloggad. Tillägget aktiveras bara på ChatGPT-sidor.
2. **Starta sidopanelen.** Klicka på ChatGPT Automation-ikonen i verktygsfältet.
3. **Ställ in dina batchalternativ** under fliken **Kontroll**:
   * **Samtidiga prompter** — hur många som körs samtidigt.
   * **Promptfördröjning** — hur länge man väntar mellan inskickningar.
   * **Spara till mapp** — undermappen för det här projektets nedladdningar.
   * **Ändra filnamn automatiskt** — slå på/av automatisk namnändring.
4. **Välj ett läge** — Textbearbetning, Ingredienser till text, Text till bild eller Bild till bild.
5. **Klistra in dina prompter och tryck på Kör.** Kön tar över härifrån.

-----

### 1. Textbearbetningsläge

Generera en batch skrivna svar — e-post, sammanfattningar, beskrivningar, manus.

1. Välj **Textbearbetning**.
2. Skriv prompter i rutan och separera varje med en **tom rad**.
3. Eller klicka på **ladda upp .txt-fil** för att importera en promptlista från en textfil.
4. Tryck på **Kör**.

**Exempel:**
```
Skriv ett vänligt uppföljningsmejl till en lead som blev tyst efter en demo.

Förvandla dessa versionsnoteringar till en ändringslogg på 3 meningar för icke-tekniska användare.

Skriv 5 slagkraftiga annonsrubriker för ett Chrome-tillägg för produktivitet.
```

---

### 2. Ingredienser-till-text-läge

Bearbeta samma uppsättning bilder eller filer tillsammans med varje prompt — perfekt för att beskriva produkter, analysera skärmdumpar eller texta en serie.

1. Välj **Ingredienser till text**.
2. Ladda upp bilderna eller komponentfilerna som ska inkluderas.
3. Ange dina prompter (tom rad mellan varje). Varje prompt körs *med* de uppladdade indata.
4. Aktivera valfritt **Lägg till karaktärsbilder automatiskt** för att bifoga filer vars namn matchar karaktärer i dina prompter.
5. Under **Inställningar**, ange **Max indatabilder per prompt** (1–3).
6. Tryck på **Kör**.

---

### 3. Text-till-bild-läge

Generera många bilder från många beskrivningar i en enda batch.

1. Välj **Text till bild**.
2. Skriv en bildbeskrivning per block, separerade med tomma rader.
3. Välj din **Bildmodell** i Inställningar.
4. Tryck på **Kör**.

**Exempel:**
```
Ett minimalistiskt produktfoto av en keramikmugg på en marmorbänk, mjukt morgonljus.

En isometrisk illustration av ett mysigt hemmakontor med växter och varma träfärger.

En djärv app-ikon i platt design: en raket inuti en rundad kvadrat, gradientbakgrund.
```

---

### 4. Bild-till-bild-läge

Förvandla en uppsättning källbilder med en vägledande prompt — stila om, förbättra eller remixa i bulk.

1. Välj **Bild till bild**.
2. Ladda upp källbilderna.
3. Ange dina prompter (tom rad mellan varje).
4. Aktivera valfritt **Lägg till karaktärsbilder automatiskt** för filnamnsbaserad matchning.
5. Under **Inställningar**, ange **Max indatabilder per prompt** (1–10).
6. Tryck på **Kör**.

---

## ⚙️ Inställningsreferens

Öppna fliken **Inställningar** för att finjustera hur ChatGPT Automation beter sig.

| Inställning | Vad den styr |
| :--- | :--- |
| **Standardläge** | Vilket läge som öppnas när du startar panelen. |
| **Utdata per prompt (Text)** | Antal textsvar att generera per prompt (1–4). |
| **Utdata per prompt (Bild)** | Antal bilder per prompt (1–50). |
| **Samtidiga prompter** | Hur många prompter som körs samtidigt (1–6). |
| **Slumpmässig fördröjning** | Slumpmässig väntan innan nästa prompt startar. |
| **Textmodell** | Vilken textmodell ChatGPT använder. |
| **Bildmodell** | Vilken modell som hanterar text-till-bild-generering. |
| **Standardpromptläge** | New Chat eller Concat (slå ihop med nästa prompt). Den sista prompten använder alltid New Chat. |
| **Standardbildläge** | New Image eller Last Image (kedja från föregående utdata). |
| **Max indatabilder (Ingredienser)** | Bilder som bifogas per prompt i Ingredienser-läget (1–3). |
| **Max indatabilder (Bild till bild)** | Källbilder per prompt i Bild-till-bild-läget (1–10). |
| **Max återförsök vid fel** | Antal nya försök när en generering misslyckas (1–20). |
| **Automatisk nedladdning (Text)** | Om färdig text sparas automatiskt. |
| **Automatisk nedladdningskvalitet (Bild)** | Av, eller spara i 1K-kvalitet. |
| **Språk** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Tips för bättre batcher

1. **Börja försiktigt.** Inled med 1 samtidig prompt och en generös fördröjning, öka sedan när du ser vad ditt konto tål.
2. **Slå hastighetsgränser med fördröjningar.** Når du gränserna? Höj **Slumpmässig fördröjning** innan du sänker antalet samtidiga.
3. **Var specifik i prompter.** Detaljerade instruktioner ger bättre, mer konsekventa batcher — vaga prompter slösar körningar.
4. **En tom rad = en prompt.** Separera alltid prompter med en tydlig tom rad så att kön tolkar dem rätt.
5. **Organisera per projekt.** Använd **Spara till mapp** så att varje batch hamnar i sin egen märkta katalog.
6. **Namnge bilder efter karaktärer.** Filer som `hero.png` eller `villain.jpg` bifogas automatiskt när **Lägg till karaktärsbilder automatiskt** är på.
7. **Kedja med Concat.** Använd *Concat*-läget för att tråda prompter till en enda konversation som bygger vidare på sig själv.
8. **Kedja bilder med Last Image.** I Bild-till-bild matar *Last Image* in varje utdata i nästa prompt.
9. **Återställ snabbt.** Om en körning stannar, tryck på **Åtgärda fel** istället för att starta om hela kön.

---

## 🔧 Felsökning

| Problem | Lösning |
| :--- | :--- |
| **Tillägget aktiveras inte** | Bekräfta att du är på [chatgpt.com](https://chatgpt.com) och uppdatera sidan (Ctrl/Cmd+R). |
| **Genereringar misslyckas hela tiden** | ChatGPT kan vara överbelastat. Tillägget gör nya försök automatiskt enligt din inställning **Max återförsök**; använd **Åtgärda fel** för att återställa manuellt. |
| **Nedladdningar sparas inte** | Stäng **av** "Fråga var varje fil ska sparas före nedladdning" i Chrome-inställningarna. |
| **Ombedd att logga in** | Logga in på ditt ChatGPT-konto i samma webbläsare. |
| **Anslutningsfel** | Uppdatera ChatGPT-fliken. Om det kvarstår, inaktivera och återaktivera tillägget. |

---

## ❓ Vanliga frågor

**Är ChatGPT Automation gratis?**
Ja — installera det från Chrome Web Store utan kostnad. Se de senaste detaljerna på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Behöver jag en OpenAI API-nyckel?**
Nej. ChatGPT Automation fungerar direkt ovanpå din vanliga chatgpt.com-session — ingen API-nyckel, ingen extra fakturering.

**Kan batchning få mitt konto flaggat?**
Tillägget använder din egen inloggade session och lägger till slumpmässiga, människolika fördröjningar. Håll dig inom rimliga gränser, håll fördröjningarna generösa och undvik extrem samtidighet för att hålla användningen naturlig.

**Hur många prompter kan jag köa samtidigt?**
Det finns ingen hård gräns i tillägget — du kan ladda hundratals. Genomströmningen beror på planens hastighetsgränser och de fördröjningar du ställer in.

**Kan det generera bilder i bulk?**
Ja. Använd **Text till bild** för att batchgenerera från beskrivningar, eller **Bild till bild** för att förvandla befintliga bilder i stor skala.

**Fungerar det i Edge, Brave eller Arc?**
Ja — alla Chromium-baserade webbläsare som stöder Chrome Web Store-tillägg.

**Vart tar mina prompter och bilder vägen?**
Allt stannar lokalt. Se **Integritet & Data** nedan.

---

## 🔒 Integritet & Data

* **Körs lokalt.** All automatiseringslogik körs i din webbläsare — dina prompter passerar aldrig våra servrar.
* **Ingen innehållsinsamling.** Vi lagrar eller överför inte dina prompter, bilder eller chatthistorik.
* **Endast lokala inställningar.** Inställningar lagras i webbläsarens lokala lagring och synkas mellan dina flikar.

Fullständiga integritetsdetaljer publiceras på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Support & Länkar

* **Webbplats:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Hämta tillägget:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=sv)
* **Felrapporter:** Använd länken "Report a bug" inuti tillägget.

---

## 📦 Version

Aktuell utgåva: **0.1.0**

---

## 📜 Licens

Copyright © 2026 ChatGPT Automation. Alla rättigheter förbehållna. Denna programvara är proprietär; obehörig kopiering eller vidaredistribution är förbjuden.

---

**Byggt för människor som kör ChatGPT i stor skala. Börja automatisera på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
