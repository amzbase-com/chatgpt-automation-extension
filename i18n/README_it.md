[![Aggiungi a Chrome — Gratis](https://img.shields.io/badge/⬇_Aggiungi_a_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=it)

# 🚀 ChatGPT Automation — Prompt in batch e generazione di immagini in serie per chatgpt.com

> **Lingue:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · **Italiano** · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** è un'estensione per Chrome che trasforma [chatgpt.com](https://chatgpt.com) in un motore di elaborazione in batch a mani libere. Invece di incollare i prompt uno alla volta, ne metti in coda decine — o centinaia — e lasci che l'estensione li invii, attenda i limiti di frequenza, catturi ogni risposta e scarichi i risultati in automatico. È pensata per chi scrive, per i marketer, per i prompt engineer e per i creator che usano ChatGPT su larga scala e sono stanchi di stare a controllare la scheda.

👉 **Scopri di più e guarda le demo su [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Cosa fa ChatGPT Automation

* **🚀 Elaborazione di prompt in batch su larga scala** — Carica una coda di prompt e vai a fare altro. L'estensione gestisce invio, generazione e raccolta per ogni prompt dell'elenco.
* **💬 Generazione di testo in serie** — Esegui in sequenza molti prompt testuali di ChatGPT, con ritardi configurabili tra l'uno e l'altro.
* **🧩 Ingredienti-in-Testo** — Allega immagini di riferimento o file di componenti a *ogni* prompt, così che ogni generazione condivida lo stesso contesto.
* **🖼️ Testo-in-Immagine in batch** — Trasforma un elenco di descrizioni in una cartella piena di immagini in una sola esecuzione.
* **🔄 Trasformazioni Immagine-in-Immagine** — Fornisci immagini sorgente più un prompt testuale per modificarle, riadattarne lo stile o aumentarne la risoluzione in serie.
* **⚙️ Un pannello di controllo completo:**
    * **Prompt concorrenti** — Elabora più prompt in parallelo per ridurre il tempo totale di esecuzione.
    * **Ritardi intelligenti e casuali** — Distanzia le richieste per restare sotto i limiti di frequenza e apparire naturale.
    * **Download automatico** — Salva ogni risultato completato su disco senza fare clic.
    * **Rinomina automatica dei file** — Mantieni ordinati gli output con nomi file automatici e prevedibili.
    * **Salva nella cartella** — Indirizza i download di ogni progetto in una sottocartella con un nome dedicato.
* **🎭 Allegato automatico delle immagini dei personaggi** — Associa i file immagine ai nomi dei personaggi presenti nei tuoi prompt e allegali automaticamente.
* **📊 Dashboard della coda in tempo reale** — Tieni traccia di avanzamento, prompt attivi e stato dal pannello laterale, in tempo reale.
* **🔧 Ripristino degli errori con un clic** — Reimposta una generazione bloccata o fallita senza riavviare l'intero batch.
* **💳 Monitoraggio di utilizzo e piano** — Accedi per vedere a colpo d'occhio il tuo piano e l'utilizzo giornaliero dei prompt.
* **🌐 Sette lingue dell'interfaccia** — English, 中文, 한국어, 日本語, Deutsch, Français e Русский.

-----

## 📥 Installazione

### Dal Chrome Web Store (consigliato)
1. Apri la [scheda di ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=it) sul Chrome Web Store.
2. Fai clic su **Aggiungi a Chrome**, poi conferma.
3. Fissa l'estensione alla barra degli strumenti, così è sempre a portata di un clic.

Funziona in qualsiasi browser basato su Chromium — Chrome, Edge, Brave, Arc e Opera.

-----

## 📖 Guida rapida

1. **Apri ChatGPT.** Vai su [chatgpt.com](https://chatgpt.com) e assicurati di aver effettuato l'accesso. L'estensione si attiva solo sulle pagine di ChatGPT.
2. **Apri il pannello laterale.** Fai clic sull'icona di ChatGPT Automation nella barra degli strumenti.
3. **Imposta le opzioni del batch** nella scheda **Controllo**:
   * **Prompt concorrenti** — quanti vengono eseguiti contemporaneamente.
   * **Ritardo dei prompt** — quanto attendere tra un invio e l'altro.
   * **Salva nella cartella** — la sottocartella per i download di questo progetto.
   * **Cambia automaticamente il nome del file** — attiva/disattiva la rinomina automatica.
4. **Scegli una modalità** — Elaborazione testo, Ingredienti in Testo, Testo in Immagine o Immagine in Immagine.
5. **Incolla i tuoi prompt e premi Esegui.** Da qui in poi se ne occupa la coda.

-----

### 1. Modalità Elaborazione testo

Genera un batch di risposte scritte — email, riepiloghi, descrizioni, script.

1. Scegli **Elaborazione testo**.
2. Digita i prompt nella casella, separando ciascuno con una **riga vuota**.
3. Oppure fai clic su **carica file .txt** per importare un elenco di prompt da un file di testo.
4. Premi **Esegui**.

**Esempio:**
```
Scrivi un'email di follow-up amichevole a un potenziale cliente che è sparito dopo una demo.

Trasforma queste note di rilascio in un changelog di 3 frasi per utenti non tecnici.

Scrivi 5 titoli pubblicitari incisivi per un'estensione Chrome per la produttività.
```

---

### 2. Modalità Ingredienti-in-Testo

Elabora lo stesso insieme di immagini o file insieme a ogni prompt — perfetto per descrivere prodotti, analizzare screenshot o creare didascalie per una serie.

1. Scegli **Ingredienti in Testo**.
2. Carica le immagini o i file di componenti da includere.
3. Inserisci i tuoi prompt (una riga vuota tra l'uno e l'altro). Ogni prompt viene eseguito *insieme* agli input caricati.
4. Facoltativamente, attiva **Aggiungi automaticamente immagini dei personaggi** per allegare i file il cui nome corrisponde ai personaggi nei tuoi prompt.
5. In **Impostazioni**, imposta **Numero massimo di immagini di input per prompt** (1–3).
6. Premi **Esegui**.

---

### 3. Modalità Testo-in-Immagine

Genera molte immagini da molte descrizioni in un unico batch.

1. Scegli **Testo in Immagine**.
2. Scrivi una descrizione di immagine per blocco, separate da righe vuote.
3. Seleziona il tuo **Modello di immagine** in Impostazioni.
4. Premi **Esegui**.

**Esempio:**
```
Una foto di prodotto minimalista di una tazza da caffè in ceramica su un piano di marmo, con morbida luce mattutina.

Un'illustrazione isometrica di un accogliente ufficio domestico con piante e calde tonalità di legno.

Un'icona app dal design piatto e deciso: un razzo all'interno di un quadrato arrotondato, sfondo a gradiente.
```

---

### 4. Modalità Immagine-in-Immagine

Trasforma un insieme di immagini sorgente con un prompt guida — riadatta lo stile, migliora o rielabora in serie.

1. Scegli **Immagine in Immagine**.
2. Carica le immagini sorgente.
3. Inserisci i tuoi prompt (una riga vuota tra l'uno e l'altro).
4. Facoltativamente, attiva **Aggiungi automaticamente immagini dei personaggi** per la corrispondenza in base al nome del file.
5. In **Impostazioni**, imposta **Numero massimo di immagini di input per prompt** (1–10).
6. Premi **Esegui**.

---

## ⚙️ Guida alle impostazioni

Apri la scheda **Impostazioni** per regolare il comportamento di ChatGPT Automation.

| Impostazione | Cosa controlla |
| :--- | :--- |
| **Modalità predefinita** | Quale modalità si apre quando avvii il pannello. |
| **Output per prompt (Testo)** | Numero di risposte testuali da generare per ogni prompt (1–4). |
| **Output per prompt (Immagine)** | Numero di immagini per prompt (1–50). |
| **Prompt concorrenti** | Quanti prompt vengono eseguiti simultaneamente (1–6). |
| **Ritardo casuale** | Attesa randomizzata prima di avviare il prompt successivo. |
| **Modello di testo** | Quale modello di testo usa ChatGPT. |
| **Modello di immagine** | Quale modello gestisce la generazione da testo a immagine. |
| **Modalità prompt predefinita** | Nuova Chat o Concatena (unisci al prompt successivo). L'ultimo prompt usa sempre Nuova Chat. |
| **Modalità immagine predefinita** | Nuova Immagine o Ultima Immagine (concatena dall'output precedente). |
| **Numero massimo di immagini di input (Ingredienti)** | Immagini allegate per prompt in modalità Ingredienti (1–3). |
| **Numero massimo di immagini di input (Immagine in Immagine)** | Immagini sorgente per prompt in modalità Immagine-in-Immagine (1–10). |
| **Numero massimo di tentativi in caso di errore** | Tentativi di ripetizione quando una generazione fallisce (1–20). |
| **Download automatico (Testo)** | Se il testo completato viene salvato automaticamente. |
| **Qualità del download automatico (Immagine)** | Disattivato, oppure salva con qualità 1K. |
| **Lingua** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Consigli per batch migliori

1. **Inizia con prudenza.** Parti con 1 prompt concorrente e un ritardo generoso, poi aumenta una volta capito quanto tollera il tuo account.
2. **Batti i limiti di frequenza con i ritardi.** Raggiungi i limiti? Aumenta il **Ritardo casuale** prima di ridurre la concorrenza.
3. **Sii specifico nei prompt.** Istruzioni dettagliate producono batch migliori e più coerenti — i prompt vaghi sprecano esecuzioni.
4. **Una riga vuota = un prompt.** Separa sempre i prompt con una chiara riga vuota, così la coda li interpreta correttamente.
5. **Organizza per progetto.** Usa **Salva nella cartella** così ogni batch finisce nella propria directory etichettata.
6. **Dai alle immagini i nomi dei personaggi.** File come `hero.png` o `villain.jpg` si allegano in automatico quando **Aggiungi automaticamente immagini dei personaggi** è attivo.
7. **Concatena con Concatena.** Usa la modalità *Concatena* per intrecciare i prompt in un'unica conversazione che si sviluppa su sé stessa.
8. **Concatena le immagini con Ultima Immagine.** In Immagine-in-Immagine, *Ultima Immagine* passa ogni output al prompt successivo.
9. **Ripristina in fretta.** Se un'esecuzione si blocca, premi **Correggi errore** invece di riavviare l'intera coda.

---

## 🔧 Risoluzione dei problemi

| Problema | Soluzione |
| :--- | :--- |
| **L'estensione non si attiva** | Verifica di essere su [chatgpt.com](https://chatgpt.com) e aggiorna la pagina (Ctrl/Cmd+R). |
| **Le generazioni continuano a fallire** | ChatGPT potrebbe essere sovraccarico. L'estensione riprova in automatico secondo l'impostazione **Numero massimo di tentativi**; usa **Correggi errore** per ripristinare manualmente. |
| **I download non vengono salvati** | **Disattiva** "Chiedi dove salvare ogni file prima di scaricarlo" nelle impostazioni di Chrome. |
| **Richiesta di accesso** | Accedi al tuo account ChatGPT nello stesso browser. |
| **Errore di connessione** | Aggiorna la scheda di ChatGPT. Se il problema persiste, disattiva e riattiva l'estensione. |

---

## ❓ Domande frequenti

**ChatGPT Automation è gratuita?**
Sì — installala dal Chrome Web Store senza alcun costo. Trovi i dettagli più recenti su [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Mi serve una chiave API di OpenAI?**
No. ChatGPT Automation funziona direttamente sulla tua normale sessione di chatgpt.com — nessuna chiave API, nessuna fatturazione aggiuntiva.

**L'elaborazione in batch può far segnalare il mio account?**
L'estensione usa la tua sessione con accesso effettuato e aggiunge ritardi casuali, simili a quelli umani. Resta entro limiti ragionevoli, mantieni ritardi generosi ed evita una concorrenza estrema per mantenere naturale l'utilizzo.

**Quanti prompt posso mettere in coda contemporaneamente?**
Non c'è un limite rigido nell'estensione — puoi caricarne centinaia. La velocità dipende dai limiti di frequenza del tuo piano e dai ritardi che imposti.

**Può generare immagini in serie?**
Sì. Usa **Testo in Immagine** per generare in batch a partire da descrizioni, oppure **Immagine in Immagine** per trasformare immagini esistenti su larga scala.

**Funziona in Edge, Brave o Arc?**
Sì — in qualsiasi browser basato su Chromium che supporti le estensioni del Chrome Web Store.

**Dove finiscono i miei prompt e le mie immagini?**
Tutto resta in locale. Vedi **Privacy e dati** qui sotto.

---

## 🔒 Privacy e dati

* **Funziona in locale.** Tutta la logica di automazione viene eseguita nel tuo browser — i tuoi prompt non passano mai dai nostri server.
* **Nessuna raccolta di contenuti.** Non memorizziamo né trasmettiamo i tuoi prompt, le tue immagini o la cronologia delle chat.
* **Impostazioni solo locali.** Le preferenze risiedono nell'archivio locale del tuo browser e si sincronizzano tra le tue schede.

I dettagli completi sulla privacy sono pubblicati su [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Supporto e link

* **Sito web:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Scarica l'estensione:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=it)
* **Segnalazioni di bug:** Usa il link "Segnala un bug" all'interno dell'estensione.

---

## 📦 Versione

Versione attuale: **0.1.0**

---

## 📜 Licenza

Copyright © 2026 ChatGPT Automation. Tutti i diritti riservati. Questo software è proprietario; la copia o la ridistribuzione non autorizzate sono vietate.

---

**Creato per chi usa ChatGPT su larga scala. Inizia ad automatizzare su [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
