[![Tilføj til Chrome — Gratis](https://img.shields.io/badge/⬇_Tilføj_til_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=da)

# 🚀 ChatGPT Automation — Batch-prompts og masseproduktion af billeder til chatgpt.com

> **Sprog:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · **Dansk** · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** er en Chrome-udvidelse, der forvandler [chatgpt.com](https://chatgpt.com) til en håndfri batch-motor. I stedet for at indsætte prompts én ad gangen, sætter du snesevis — eller hundredvis — af prompts i kø og lader udvidelsen sende dem af sted, vente rate-grænserne ud, opfange hvert svar og downloade resultaterne automatisk. Den er bygget til forfattere, marketingfolk, prompt-ingeniører og kreative, der bruger ChatGPT i stor skala og er trætte af at sidde barnepige for fanen.

👉 **Lær mere og se demoer på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Hvad ChatGPT Automation gør

* **🚀 Batch-behandling af prompts i stor skala** — Indlæs en kø af prompts og gå din vej. Udvidelsen klarer afsendelse, generering og indsamling for hver eneste prompt på listen.
* **💬 Masseproduktion af tekst** — Kør mange ChatGPT-tekstprompts i træk med konfigurerbare forsinkelser mellem hver.
* **🧩 Ingredienser-til-tekst** — Vedhæft referencebilleder eller komponentfiler til *hver* prompt, så hver generering deler den samme kontekst.
* **🖼️ Batch tekst-til-billede** — Forvandl en liste af beskrivelser til en mappe fyldt med billeder på én kørsel.
* **🔄 Billede-til-billede-transformationer** — Tilfør kildebilleder plus en tekstprompt for at redigere, omstilisere eller opskalere dem i bulk.
* **⚙️ Et komplet kontrolpanel:**
    * **Samtidige prompts** — Behandl flere prompts parallelt for at skære ned på den samlede køretid.
    * **Smarte, randomiserede forsinkelser** — Spred dine forespørgsler ud for at holde dig under rate-grænserne og virke naturlig.
    * **Auto-download** — Gem hvert færdigt resultat på disken uden at klikke.
    * **Automatisk filnavngivning** — Hold dine output pæne med automatiske, forudsigelige filnavne.
    * **Gem-til-mappe** — Send hvert projekts downloads til sin egen navngivne undermappe.
* **🎭 Auto-vedhæft karakterbilleder** — Match billedfiler til karakternavne fundet i dine prompts, og vedhæft dem automatisk.
* **📊 Live kø-dashboard** — Følg fremskridt, aktive prompts og status fra sidepanelet i realtid.
* **🔧 Fejlretning med ét klik** — Nulstil en fastlåst eller mislykket generering uden at genstarte hele batchen.
* **💳 Forbrugs- og abonnementssporing** — Log ind for at se dit abonnement og dit daglige prompt-forbrug med et enkelt blik.
* **🌐 Syv UI-sprog** — English, 中文, 한국어, 日本語, Deutsch, Français og Русский.

-----

## 📥 Installation

### Fra Chrome Web Store (anbefalet)
1. Åbn [ChatGPT Automation-siden](https://github.com/amzbase-com/chatgpt-automation-extension?hl=da) i Chrome Web Store.
2. Klik på **Tilføj til Chrome**, og bekræft.
3. Fastgør udvidelsen til din værktøjslinje, så den altid er ét klik væk.

Virker i enhver Chromium-baseret browser — Chrome, Edge, Brave, Arc og Opera.

-----

## 📖 Hurtig start

1. **Åbn ChatGPT.** Gå til [chatgpt.com](https://chatgpt.com), og sørg for, at du er logget ind. Udvidelsen aktiveres kun på ChatGPT-sider.
2. **Åbn sidepanelet.** Klik på ChatGPT Automation-ikonet i din værktøjslinje.
3. **Indstil dine batch-valg** under fanen **Kontrol**:
   * **Samtidige prompts** — hvor mange der kører på én gang.
   * **Prompt-forsinkelse** — hvor længe der skal ventes mellem afsendelser.
   * **Gem til mappe** — undermappen til dette projekts downloads.
   * **Skift filnavn automatisk** — slå automatisk omdøbning til/fra.
4. **Vælg en tilstand** — Tekstbehandling, Ingredienser til tekst, Tekst til billede eller Billede til billede.
5. **Indsæt dine prompts, og tryk på Kør.** Køen overtager herfra.

-----

### 1. Tekstbehandlingstilstand

Generér en batch af skriftlige svar — e-mails, resuméer, beskrivelser, manuskripter.

1. Vælg **Tekstbehandling**.
2. Skriv prompts i feltet, og adskil hver enkelt med en **tom linje**.
3. Eller klik på **upload .txt-fil** for at importere en prompt-liste fra en tekstfil.
4. Tryk på **Kør**.

**Eksempel:**
```
Skriv en venlig opfølgende e-mail til en lead, der gik i stå efter en demo.

Lav disse releasenoter om til en changelog på 3 sætninger til ikke-tekniske brugere.

Skriv 5 fængende reklameoverskrifter til en Chrome-udvidelse for produktivitet.
```

---

### 2. Ingredienser-til-tekst-tilstand

Behandl det samme sæt af billeder eller filer sammen med hver prompt — perfekt til at beskrive produkter, analysere skærmbilleder eller tekste en serie.

1. Vælg **Ingredienser til tekst**.
2. Upload de billeder eller komponentfiler, der skal inkluderes.
3. Indtast dine prompts (tom linje mellem hver). Hver prompt kører *med* de uploadede input.
4. Aktivér eventuelt **Auto-tilføj karakterbilleder** for at vedhæfte filer, hvis navne matcher karakterer i dine prompts.
5. Under **Indstillinger** angives **Maks. inputbilleder pr. prompt** (1–3).
6. Tryk på **Kør**.

---

### 3. Tekst-til-billede-tilstand

Generér mange billeder ud fra mange beskrivelser i én enkelt batch.

1. Vælg **Tekst til billede**.
2. Skriv én billedbeskrivelse pr. blok, adskilt af tomme linjer.
3. Vælg din **Billedmodel** i Indstillinger.
4. Tryk på **Kør**.

**Eksempel:**
```
Et minimalistisk produktfoto af et keramikkrus på en marmorbordplade, blødt morgenlys.

En isometrisk illustration af et hyggeligt hjemmekontor med planter og varme træfarver.

Et fed, fladt designet app-ikon: en raket inde i en afrundet firkant, gradient-baggrund.
```

---

### 4. Billede-til-billede-tilstand

Transformér et sæt kildebilleder med en styrende prompt — omstiliser, forbedr eller remix i bulk.

1. Vælg **Billede til billede**.
2. Upload kildebillederne.
3. Indtast dine prompts (tom linje mellem hver).
4. Aktivér eventuelt **Auto-tilføj karakterbilleder** for matchning baseret på filnavn.
5. Under **Indstillinger** angives **Maks. inputbilleder pr. prompt** (1–10).
6. Tryk på **Kør**.

---

## ⚙️ Indstillingsoversigt

Åbn fanen **Indstillinger** for at finjustere, hvordan ChatGPT Automation opfører sig.

| Indstilling | Hvad den styrer |
| :--- | :--- |
| **Standardtilstand** | Hvilken tilstand der åbnes, når du starter panelet. |
| **Output pr. prompt (Tekst)** | Antal tekstsvar, der skal genereres pr. prompt (1–4). |
| **Output pr. prompt (Billede)** | Antal billeder pr. prompt (1–50). |
| **Samtidige prompts** | Hvor mange prompts der kører samtidigt (1–6). |
| **Tilfældig forsinkelse** | Randomiseret ventetid før start på næste prompt. |
| **Tekstmodel** | Hvilken tekstmodel ChatGPT bruger. |
| **Billedmodel** | Hvilken model der håndterer tekst-til-billede-generering. |
| **Standard prompt-tilstand** | Ny chat eller Sammenkæd (flet med den næste prompt). Den sidste prompt bruger altid Ny chat. |
| **Standard billedtilstand** | Nyt billede eller Sidste billede (kæd videre fra det forrige output). |
| **Maks. inputbilleder (Ingredienser)** | Billeder vedhæftet pr. prompt i Ingredienser-tilstand (1–3). |
| **Maks. inputbilleder (Billede til billede)** | Kildebilleder pr. prompt i Billede-til-billede-tilstand (1–10). |
| **Maks. genforsøg ved fejl** | Antal genforsøg, når en generering mislykkes (1–20). |
| **Auto-download (Tekst)** | Om færdig tekst gemmes automatisk. |
| **Auto-download-kvalitet (Billede)** | Fra, eller gem i 1K-kvalitet. |
| **Sprog** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Tips til bedre batches

1. **Start forsigtigt.** Begynd med 1 samtidig prompt og en rundhåndet forsinkelse, og skru så op, når du ser, hvad din konto kan tåle.
2. **Slå rate-grænser med forsinkelser.** Rammer du grænserne? Hæv den **Tilfældige forsinkelse**, før du sænker samtidigheden.
3. **Vær specifik i dine prompts.** Detaljerede instruktioner giver bedre og mere ensartede batches — vage prompts spilder kørsler.
4. **Én tom linje = én prompt.** Adskil altid prompts med en tydelig tom linje, så køen fortolker dem korrekt.
5. **Organisér pr. projekt.** Brug **Gem til mappe**, så hver batch lander i sin egen mærkede mappe.
6. **Navngiv billeder efter karakterer.** Filer som `hero.png` eller `villain.jpg` vedhæftes automatisk, når **Auto-tilføj karakterbilleder** er slået til.
7. **Kæd sammen med Sammenkæd.** Brug *Sammenkæd*-tilstand til at flette prompts ind i én enkelt samtale, der bygger videre på sig selv.
8. **Kæd billeder med Sidste billede.** I Billede-til-billede fører *Sidste billede* hvert output videre ind i den næste prompt.
9. **Kom hurtigt på fode.** Hvis en kørsel går i stå, så tryk på **Ret fejl** i stedet for at genstarte hele køen.

---

## 🔧 Fejlfinding

| Problem | Løsning |
| :--- | :--- |
| **Udvidelsen vil ikke aktiveres** | Bekræft, at du er på [chatgpt.com](https://chatgpt.com), og opdater siden (Ctrl/Cmd+R). |
| **Genereringer bliver ved med at mislykkes** | ChatGPT kan være overbelastet. Udvidelsen genforsøger automatisk i henhold til din **Maks. genforsøg**-indstilling; brug **Ret fejl** til at komme på fode manuelt. |
| **Downloads gemmes ikke** | Slå **fra** for "Spørg, hvor hver fil skal gemmes, før download" i Chrome-indstillingerne. |
| **Bedt om at logge ind** | Log ind på din ChatGPT-konto i den samme browser. |
| **Forbindelsesfejl** | Opdater ChatGPT-fanen. Hvis det fortsætter, så slå udvidelsen fra og til igen. |

---

## ❓ Ofte stillede spørgsmål

**Er ChatGPT Automation gratis?**
Ja — installér den fra Chrome Web Store uden omkostninger. Se de nyeste detaljer på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Har jeg brug for en OpenAI API-nøgle?**
Nej. ChatGPT Automation virker direkte oven på din normale chatgpt.com-session — ingen API-nøgle, ingen ekstra fakturering.

**Får batching min konto markeret?**
Udvidelsen bruger din egen indloggede session og tilføjer randomiserede, menneskelignende forsinkelser. Hold dig inden for rimelige grænser, hold forsinkelserne rundhåndede, og undgå ekstrem samtidighed for at holde forbruget naturligt.

**Hvor mange prompts kan jeg sætte i kø ad gangen?**
Der er ingen hård grænse i udvidelsen — du kan indlæse hundredvis. Gennemløbet afhænger af dit abonnements rate-grænser og de forsinkelser, du indstiller.

**Kan den generere billeder i bulk?**
Ja. Brug **Tekst til billede** til at batch-generere ud fra beskrivelser, eller **Billede til billede** til at transformere eksisterende billeder i stor skala.

**Virker den i Edge, Brave eller Arc?**
Ja — enhver Chromium-baseret browser, der understøtter Chrome Web Store-udvidelser.

**Hvor ender mine prompts og billeder?**
Alt forbliver lokalt. Se **Privatliv og data** nedenfor.

---

## 🔒 Privatliv og data

* **Kører lokalt.** Al automatiseringslogik udføres i din browser — dine prompts passerer aldrig gennem vores servere.
* **Ingen indsamling af indhold.** Vi gemmer eller sender ikke dine prompts, billeder eller chathistorik.
* **Indstillinger kun lokalt.** Præferencer ligger i din browsers lokale lager og synkroniserer på tværs af dine faner.

Fulde detaljer om privatliv er offentliggjort på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Support og links

* **Websted:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Hent udvidelsen:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=da)
* **Fejlrapporter:** Brug "Rapportér en fejl"-linket inde i udvidelsen.

---

## 📦 Version

Nuværende udgivelse: **0.1.0**

---

## 📜 Licens

Copyright © 2026 ChatGPT Automation. Alle rettigheder forbeholdes. Denne software er proprietær; uautoriseret kopiering eller videredistribution er forbudt.

---

**Bygget til folk, der bruger ChatGPT i stor skala. Begynd at automatisere på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
