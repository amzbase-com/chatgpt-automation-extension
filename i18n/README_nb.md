[![Legg til i Chrome — Gratis](https://img.shields.io/badge/⬇_Legg_til_i_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=nb)

# 🚀 ChatGPT Automation — Batch-prompter og masseproduksjon av bilder for chatgpt.com

> **Språk:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · **Norsk Bokmål** · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** er en Chrome-utvidelse som gjør [chatgpt.com](https://chatgpt.com) om til en håndfri batch-motor. I stedet for å lime inn prompter én om gangen, setter du dusinvis — eller hundrevis — av prompter i kø og lar utvidelsen sende dem inn, vente ut frekvensgrensene, fange hvert svar og laste ned resultatene automatisk. Den er laget for skribenter, markedsførere, prompt-ingeniører og kreatører som kjører ChatGPT i stor skala og er lei av å passe på fanen.

👉 **Lær mer og se demoer på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Hva ChatGPT Automation gjør

* **🚀 Batch-behandling av prompter i stor skala** — Last inn en kø med prompter og gå din vei. Utvidelsen håndterer innsending, generering og innsamling for hver prompt i listen.
* **💬 Massegenerering av tekst** — Kjør mange ChatGPT-tekstprompter på rad med konfigurerbare forsinkelser mellom hver.
* **🧩 Ingredienser til tekst** — Legg ved referansebilder eller komponentfiler til *hver* prompt, slik at hver generering deler samme kontekst.
* **🖼️ Batch tekst-til-bilde** — Gjør en liste med beskrivelser om til en mappe full av bilder på én kjøring.
* **🔄 Bilde-til-bilde-transformasjoner** — Mat inn kildebilder pluss en tekstprompt for å redigere, restile eller oppskalere dem i bulk.
* **⚙️ Et komplett kontrollpanel:**
    * **Samtidige prompter** — Behandle flere prompter parallelt for å redusere total kjøretid.
    * **Smarte, tilfeldige forsinkelser** — Spre forespørslene for å holde deg under frekvensgrensene og se naturlig ut.
    * **Automatisk nedlasting** — Lagre hvert ferdige resultat til disk uten å klikke.
    * **Automatisk filomdøping** — Hold utdataene ryddige med automatiske, forutsigbare filnavn.
    * **Lagre til mappe** — Rut hvert prosjekts nedlastinger til sin egen navngitte undermappe.
* **🎭 Legg ved karakterbilder automatisk** — Match bildefiler mot karakternavn funnet i promptene dine og legg dem ved automatisk.
* **📊 Sanntids kø-dashbord** — Følg fremdrift, aktive prompter og status fra sidepanelet i sanntid.
* **🔧 Feilretting med ett klikk** — Tilbakestill en fastlåst eller mislykket generering uten å starte hele batchen på nytt.
* **💳 Sporing av bruk og abonnement** — Logg inn for å se abonnementet ditt og daglig promptbruk med et blikk.
* **🌐 Sju grensesnittspråk** — English, 中文, 한국어, 日本語, Deutsch, Français og Русский.

-----

## 📥 Installasjon

### Fra Chrome Web Store (anbefalt)
1. Åpne [ChatGPT Automation-oppføringen](https://github.com/amzbase-com/chatgpt-automation-extension?hl=nb) i Chrome Web Store.
2. Klikk **Legg til i Chrome**, og bekreft.
3. Fest utvidelsen til verktøylinjen så den alltid er ett klikk unna.

Fungerer i alle Chromium-baserte nettlesere — Chrome, Edge, Brave, Arc og Opera.

-----

## 📖 Hurtigstart

1. **Åpne ChatGPT.** Gå til [chatgpt.com](https://chatgpt.com) og sørg for at du er logget inn. Utvidelsen aktiveres bare på ChatGPT-sider.
2. **Start sidepanelet.** Klikk på ChatGPT Automation-ikonet i verktøylinjen.
3. **Still inn batch-alternativene** under fanen **Kontroll**:
   * **Samtidige prompter** — hvor mange som kjører samtidig.
   * **Prompt-forsinkelse** — hvor lenge man venter mellom innsendinger.
   * **Lagre til mappe** — undermappen for dette prosjektets nedlastinger.
   * **Endre filnavn automatisk** — slå automatisk omdøping på/av.
4. **Velg en modus** — Tekstbehandling, Ingredienser til tekst, Tekst til bilde eller Bilde til bilde.
5. **Lim inn promptene dine og trykk Kjør.** Køen tar over herfra.

-----

### 1. Tekstbehandlingsmodus

Generer en batch med skriftlige svar — e-poster, sammendrag, beskrivelser, manus.

1. Velg **Tekstbehandling**.
2. Skriv prompter i boksen og skill hver med en **tom linje**.
3. Eller klikk **last opp .txt-fil** for å importere en promptliste fra en tekstfil.
4. Trykk **Kjør**.

**Eksempel:**
```
Skriv en vennlig oppfølgings-e-post til en lead som ble stille etter en demo.

Gjør disse versjonsmerknadene om til en tresetnings endringslogg for ikke-tekniske brukere.

Skriv 5 slagkraftige annonseoverskrifter for en Chrome-utvidelse for produktivitet.
```

---

### 2. Ingredienser-til-tekst-modus

Behandle det samme settet med bilder eller filer sammen med hver prompt — perfekt for å beskrive produkter, analysere skjermbilder eller tekste en serie.

1. Velg **Ingredienser til tekst**.
2. Last opp bildene eller komponentfilene som skal inkluderes.
3. Skriv inn promptene dine (tom linje mellom hver). Hver prompt kjører *med* de opplastede inndataene.
4. Slå eventuelt på **Legg til karakterbilder automatisk** for å legge ved filer hvis navn matcher karakterer i promptene dine.
5. Under **Innstillinger** setter du **Maks inndatabilder per prompt** (1–3).
6. Trykk **Kjør**.

---

### 3. Tekst-til-bilde-modus

Generer mange bilder fra mange beskrivelser i én enkelt batch.

1. Velg **Tekst til bilde**.
2. Skriv én bildebeskrivelse per blokk, skilt med tomme linjer.
3. Velg din **Bildemodell** i Innstillinger.
4. Trykk **Kjør**.

**Eksempel:**
```
Et minimalistisk produktfoto av en keramikkrus på en marmorbenk, mykt morgenlys.

En isometrisk illustrasjon av et koselig hjemmekontor med planter og varme tretoner.

Et dristig app-ikon i flatt design: en rakett inni en avrundet firkant, gradientbakgrunn.
```

---

### 4. Bilde-til-bilde-modus

Transformer et sett med kildebilder med en veiledende prompt — restil, forbedre eller remiks i bulk.

1. Velg **Bilde til bilde**.
2. Last opp kildebildene.
3. Skriv inn promptene dine (tom linje mellom hver).
4. Slå eventuelt på **Legg til karakterbilder automatisk** for matching basert på filnavn.
5. Under **Innstillinger** setter du **Maks inndatabilder per prompt** (1–10).
6. Trykk **Kjør**.

---

## ⚙️ Innstillingsoversikt

Åpne fanen **Innstillinger** for å finjustere hvordan ChatGPT Automation oppfører seg.

| Innstilling | Hva den styrer |
| :--- | :--- |
| **Standardmodus** | Hvilken modus som åpnes når du starter panelet. |
| **Utdata per prompt (Tekst)** | Antall tekstsvar som skal genereres per prompt (1–4). |
| **Utdata per prompt (Bilde)** | Antall bilder per prompt (1–50). |
| **Samtidige prompter** | Hvor mange prompter som kjører samtidig (1–6). |
| **Tilfeldig forsinkelse** | Tilfeldig venting før neste prompt starter. |
| **Tekstmodell** | Hvilken tekstmodell ChatGPT bruker. |
| **Bildemodell** | Hvilken modell som håndterer tekst-til-bilde-generering. |
| **Standard promptmodus** | New Chat eller Concat (slå sammen med neste prompt). Den siste prompten bruker alltid New Chat. |
| **Standard bildemodus** | New Image eller Last Image (lenke fra forrige utdata). |
| **Maks inndatabilder (Ingredienser)** | Bilder vedlagt per prompt i Ingredienser-modus (1–3). |
| **Maks inndatabilder (Bilde til bilde)** | Kildebilder per prompt i Bilde-til-bilde-modus (1–10). |
| **Maks nye forsøk ved feil** | Antall nye forsøk når en generering mislykkes (1–20). |
| **Automatisk nedlasting (Tekst)** | Om ferdig tekst lagres automatisk. |
| **Automatisk nedlastingskvalitet (Bilde)** | Av, eller lagre i 1K-kvalitet. |
| **Språk** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Tips for bedre batcher

1. **Start forsiktig.** Begynn med 1 samtidig prompt og en romslig forsinkelse, og øk så når du ser hva kontoen din tåler.
2. **Slå frekvensgrenser med forsinkelser.** Treffer du grensene? Øk **Tilfeldig forsinkelse** før du senker samtidigheten.
3. **Vær spesifikk i promptene.** Detaljerte instruksjoner gir bedre, mer konsistente batcher — vage prompter sløser med kjøringer.
4. **Én tom linje = én prompt.** Skill alltid prompter med en tydelig tom linje slik at køen tolker dem riktig.
5. **Organiser etter prosjekt.** Bruk **Lagre til mappe** slik at hver batch havner i sin egen merkede katalog.
6. **Navngi bilder etter karakterer.** Filer som `hero.png` eller `villain.jpg` legges ved automatisk når **Legg til karakterbilder automatisk** er på.
7. **Lenk med Concat.** Bruk *Concat*-modus til å tråde prompter inn i én enkelt samtale som bygger videre på seg selv.
8. **Lenk bilder med Last Image.** I Bilde-til-bilde mater *Last Image* hvert utdata inn i neste prompt.
9. **Gjenopprett raskt.** Hvis en kjøring stopper opp, trykk **Rett feil** i stedet for å starte hele køen på nytt.

---

## 🔧 Feilsøking

| Problem | Løsning |
| :--- | :--- |
| **Utvidelsen aktiveres ikke** | Bekreft at du er på [chatgpt.com](https://chatgpt.com) og oppdater siden (Ctrl/Cmd+R). |
| **Genereringer mislykkes stadig** | ChatGPT kan være overbelastet. Utvidelsen prøver automatisk på nytt i henhold til innstillingen **Maks nye forsøk**; bruk **Rett feil** for å gjenopprette manuelt. |
| **Nedlastinger lagres ikke** | Slå **av** «Spør hvor hver fil skal lagres før nedlasting» i Chrome-innstillingene. |
| **Bedt om å logge inn** | Logg inn på ChatGPT-kontoen din i samme nettleser. |
| **Tilkoblingsfeil** | Oppdater ChatGPT-fanen. Hvis det vedvarer, deaktiver og reaktiver utvidelsen. |

---

## ❓ Vanlige spørsmål

**Er ChatGPT Automation gratis?**
Ja — installer den fra Chrome Web Store uten kostnad. Se de nyeste detaljene på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Trenger jeg en OpenAI API-nøkkel?**
Nei. ChatGPT Automation fungerer direkte oppå din vanlige chatgpt.com-økt — ingen API-nøkkel, ingen ekstra fakturering.

**Kan batching få kontoen min flagget?**
Utvidelsen bruker din egen innloggede økt og legger til tilfeldige, menneskelignende forsinkelser. Hold deg innenfor rimelige grenser, hold forsinkelsene romslige og unngå ekstrem samtidighet for å holde bruken naturlig.

**Hvor mange prompter kan jeg sette i kø samtidig?**
Det finnes ingen hard grense i utvidelsen — du kan laste inn hundrevis. Gjennomstrømningen avhenger av abonnementets frekvensgrenser og forsinkelsene du angir.

**Kan den generere bilder i bulk?**
Ja. Bruk **Tekst til bilde** for å batch-generere fra beskrivelser, eller **Bilde til bilde** for å transformere eksisterende bilder i stor skala.

**Fungerer den i Edge, Brave eller Arc?**
Ja — alle Chromium-baserte nettlesere som støtter Chrome Web Store-utvidelser.

**Hvor havner promptene og bildene mine?**
Alt blir lokalt. Se **Personvern og data** nedenfor.

---

## 🔒 Personvern og data

* **Kjører lokalt.** All automatiseringslogikk kjøres i nettleseren din — promptene dine går aldri gjennom våre servere.
* **Ingen innholdsinnsamling.** Vi lagrer eller overfører ikke promptene, bildene eller chatteloggen din.
* **Kun lokale innstillinger.** Innstillinger bor i nettleserens lokale lagring og synkroniseres på tvers av fanene dine.

Fullstendige personverndetaljer er publisert på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Støtte og lenker

* **Nettsted:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Hent utvidelsen:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=nb)
* **Feilrapporter:** Bruk lenken «Report a bug» inne i utvidelsen.

---

## 📦 Versjon

Gjeldende utgivelse: **0.1.0**

---

## 📜 Lisens

Copyright © 2026 ChatGPT Automation. Med enerett. Denne programvaren er proprietær; uautorisert kopiering eller redistribusjon er forbudt.

---

**Laget for folk som kjører ChatGPT i stor skala. Begynn å automatisere på [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
