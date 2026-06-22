[![Afegeix a Chrome — Gratis](https://img.shields.io/badge/⬇_Afegeix_a_Chrome-Gratis-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=ca)

# 🚀 ChatGPT Automation — Indicacions per lots i generació massiva d'imatges per a chatgpt.com

> **Idiomes:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · [Français](README_fr.md) · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · **Català** · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** és una extensió de Chrome que converteix [chatgpt.com](https://chatgpt.com) en un motor de processament per lots sense intervenció manual. En lloc d'enganxar les indicacions d'una en una, en pots posar a la cua dotzenes —o centenars— i deixar que l'extensió les enviï, esperi els límits de freqüència, capturi cada resposta i baixi els resultats automàticament. Està feta per a escriptors, especialistes en màrqueting, enginyers d'indicacions i creadors que fan servir ChatGPT a gran escala i estan cansats de vigilar la pestanya.

👉 **Obtén més informació i mira demostracions a [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Què fa ChatGPT Automation

* **🚀 Processament d'indicacions per lots a gran escala** — Carrega una cua d'indicacions i oblida-te'n. L'extensió s'encarrega de l'enviament, la generació i la recollida de cada indicació de la llista.
* **💬 Generació massiva de text** — Executa moltes indicacions de text de ChatGPT una rere l'altra amb retards configurables entre cadascuna.
* **🧩 D'ingredients a text** — Adjunta imatges de referència o fitxers de components a *cada* indicació perquè totes les generacions comparteixin el mateix context.
* **🖼️ De text a imatge per lots** — Converteix una llista de descripcions en una carpeta plena d'imatges en una sola execució.
* **🔄 Transformacions d'imatge a imatge** — Proporciona imatges d'origen més una indicació de text per editar-les, canviar-ne l'estil o ampliar-les en massa.
* **⚙️ Un panell de control complet:**
    * **Indicacions concurrents** — Processa diverses indicacions en paral·lel per reduir el temps total d'execució.
    * **Retards intel·ligents i aleatoris** — Espaia les sol·licituds per mantenir-te dins dels límits de freqüència i semblar natural.
    * **Baixada automàtica** — Desa cada resultat acabat al disc sense fer cap clic.
    * **Canvi de nom automàtic de fitxers** — Mantén els resultats endreçats amb noms de fitxer automàtics i previsibles.
    * **Desa a la carpeta** — Dirigeix les baixades de cada projecte a la seva pròpia subcarpeta amb nom.
* **🎭 Adjunció automàtica d'imatges de personatges** — Fes coincidir els fitxers d'imatge amb els noms de personatges que apareixen a les teves indicacions i adjunta'ls automàticament.
* **📊 Tauler de cua en directe** — Fes el seguiment del progrés, les indicacions actives i l'estat des del panell lateral en temps real.
* **🔧 Recuperació d'errors amb un sol clic** — Reinicia una generació encallada o fallida sense reiniciar tot el lot.
* **💳 Seguiment d'ús i de pla** — Inicia sessió per veure el teu pla i l'ús diari d'indicacions d'un cop d'ull.
* **🌐 Set idiomes d'interfície** — English, 中文, 한국어, 日本語, Deutsch, Français i Русский.

-----

## 📥 Instal·lació

### Des de la Chrome Web Store (recomanat)
1. Obre la [fitxa de ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=ca) a la Chrome Web Store.
2. Fes clic a **Afegeix a Chrome** i després confirma.
3. Ancora l'extensió a la barra d'eines perquè sempre la tinguis a un clic de distància.

Funciona en qualsevol navegador basat en Chromium — Chrome, Edge, Brave, Arc i Opera.

-----

## 📖 Inici ràpid

1. **Obre ChatGPT.** Ves a [chatgpt.com](https://chatgpt.com) i assegura't que hi has iniciat sessió. L'extensió només s'activa a les pàgines de ChatGPT.
2. **Obre el panell lateral.** Fes clic a la icona de ChatGPT Automation a la barra d'eines.
3. **Configura les opcions del lot** a la pestanya **Control**:
   * **Indicacions concurrents** — quantes s'executen alhora.
   * **Retard entre indicacions** — quant de temps s'espera entre enviaments.
   * **Desa a la carpeta** — la subcarpeta per a les baixades d'aquest projecte.
   * **Canvi automàtic de nom de fitxer** — activa o desactiva el canvi de nom automàtic.
4. **Tria un mode** — Processament de text, D'ingredients a text, De text a imatge o D'imatge a imatge.
5. **Enganxa les teves indicacions i prem Executa.** La cua s'encarrega de la resta.

-----

### 1. Mode de processament de text

Genera un lot de respostes escrites — correus electrònics, resums, descripcions, guions.

1. Tria **Processament de text**.
2. Escriu les indicacions al quadre, separant-ne cadascuna amb una **línia en blanc**.
3. O fes clic a **carrega un fitxer .txt** per importar una llista d'indicacions des d'un fitxer de text.
4. Prem **Executa**.

**Exemple:**
```
Redacta un correu de seguiment amistós per a un client potencial que va deixar de respondre després d'una demostració.

Converteix aquestes notes de la versió en un registre de canvis de 3 frases per a usuaris no tècnics.

Escriu 5 titulars publicitaris contundents per a una extensió de Chrome de productivitat.
```

---

### 2. Mode d'ingredients a text

Processa el mateix conjunt d'imatges o fitxers juntament amb cada indicació — perfecte per descriure productes, analitzar captures de pantalla o posar peus de foto a una sèrie.

1. Tria **D'ingredients a text**.
2. Carrega les imatges o els fitxers de components que vols incloure.
3. Introdueix les teves indicacions (una línia en blanc entre cadascuna). Cada indicació s'executa *amb* les entrades carregades.
4. Opcionalment, activa **Afegeix imatges de personatges automàticament** per adjuntar fitxers els noms dels quals coincideixin amb personatges de les teves indicacions.
5. A **Configuració**, defineix **Màxim d'imatges d'entrada per indicació** (1–3).
6. Prem **Executa**.

---

### 3. Mode de text a imatge

Genera moltes imatges a partir de moltes descripcions en un sol lot.

1. Tria **De text a imatge**.
2. Escriu una descripció d'imatge per bloc, separades per línies en blanc.
3. Tria el teu **Model d'imatge** a Configuració.
4. Prem **Executa**.

**Exemple:**
```
Una foto de producte minimalista d'una tassa de cafè de ceràmica sobre un taulell de marbre, amb una llum suau de matí.

Una il·lustració isomètrica d'un acollidor despatx domèstic amb plantes i tons càlids de fusta.

Una icona d'aplicació de disseny pla i atrevit: un coet dins d'un quadrat arrodonit, amb fons degradat.
```

---

### 4. Mode d'imatge a imatge

Transforma un conjunt d'imatges d'origen amb una indicació orientativa — canvia'n l'estil, millora-les o remescla-les en massa.

1. Tria **D'imatge a imatge**.
2. Carrega les imatges d'origen.
3. Introdueix les teves indicacions (una línia en blanc entre cadascuna).
4. Opcionalment, activa **Afegeix imatges de personatges automàticament** per a la coincidència basada en el nom de fitxer.
5. A **Configuració**, defineix **Màxim d'imatges d'entrada per indicació** (1–10).
6. Prem **Executa**.

---

## ⚙️ Referència de configuració

Obre la pestanya **Configuració** per ajustar el comportament de ChatGPT Automation.

| Configuració | Què controla |
| :--- | :--- |
| **Mode per defecte** | Quin mode s'obre quan obres el panell. |
| **Sortides per indicació (text)** | Nombre de respostes de text que es generen per indicació (1–4). |
| **Sortides per indicació (imatge)** | Nombre d'imatges per indicació (1–50). |
| **Indicacions concurrents** | Quantes indicacions s'executen simultàniament (1–6). |
| **Retard aleatori** | Espera aleatòria abans de començar la indicació següent. |
| **Model de text** | Quin model de text fa servir ChatGPT. |
| **Model d'imatge** | Quin model s'encarrega de la generació de text a imatge. |
| **Mode d'indicació per defecte** | Xat nou o Concatenar (fusiona amb la indicació següent). La indicació final sempre fa servir Xat nou. |
| **Mode d'imatge per defecte** | Imatge nova o Última imatge (encadena a partir de la sortida anterior). |
| **Màxim d'imatges d'entrada (ingredients)** | Imatges adjuntes per indicació en el mode d'ingredients (1–3). |
| **Màxim d'imatges d'entrada (d'imatge a imatge)** | Imatges d'origen per indicació en el mode d'imatge a imatge (1–10). |
| **Màxim de reintents en cas d'error** | Intents de reintent quan falla una generació (1–20). |
| **Baixada automàtica (text)** | Si el text acabat es desa automàticament. |
| **Qualitat de baixada automàtica (imatge)** | Desactivada, o desar amb qualitat 1K. |
| **Idioma** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Consells per a lots millors

1. **Comença amb prudència.** Comença amb 1 indicació concurrent i un retard generós, i després augmenta el ritme un cop vegis què tolera el teu compte.
2. **Supera els límits de freqüència amb retards.** Arribes als límits? Augmenta el **Retard aleatori** abans de reduir la concurrència.
3. **Sigues específic en les indicacions.** Les instruccions detallades produeixen lots millors i més coherents — les indicacions vagues malgasten execucions.
4. **Una línia en blanc = una indicació.** Separa sempre les indicacions amb una línia en blanc clara perquè la cua les analitzi correctament.
5. **Organitza per projecte.** Fes servir **Desa a la carpeta** perquè cada lot acabi al seu propi directori amb etiqueta.
6. **Posa als fitxers el nom dels personatges.** Els fitxers com ara `hero.png` o `villain.jpg` s'adjunten automàticament quan **Afegeix imatges de personatges automàticament** està activat.
7. **Encadena amb Concatenar.** Fes servir el mode *Concatenar* per enfilar les indicacions en una única conversa que es construeix sobre si mateixa.
8. **Encadena imatges amb Última imatge.** En el mode d'imatge a imatge, *Última imatge* alimenta cada sortida a la indicació següent.
9. **Recupera't ràpidament.** Si una execució s'encalla, prem **Corregeix l'error** en lloc de reiniciar tota la cua.

---

## 🔧 Resolució de problemes

| Problema | Solució |
| :--- | :--- |
| **L'extensió no s'activa** | Confirma que ets a [chatgpt.com](https://chatgpt.com) i actualitza la pàgina (Ctrl/Cmd+R). |
| **Les generacions fallen contínuament** | Pot ser que ChatGPT estigui sobrecarregat. L'extensió reintenta automàticament segons la teva configuració de **Màxim de reintents**; fes servir **Corregeix l'error** per recuperar-te manualment. |
| **Les baixades no es desen** | **Desactiva** "Pregunta on desar cada fitxer abans de baixar-lo" a la configuració de Chrome. |
| **Et demana que iniciïs sessió** | Inicia sessió al teu compte de ChatGPT al mateix navegador. |
| **Error de connexió** | Actualitza la pestanya de ChatGPT. Si persisteix, desactiva i torna a activar l'extensió. |

---

## ❓ Preguntes freqüents

**ChatGPT Automation és gratuïta?**
Sí — instal·la-la des de la Chrome Web Store sense cap cost. Consulta els últims detalls a [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Necessito una clau d'API d'OpenAI?**
No. ChatGPT Automation funciona directament sobre la teva sessió normal de chatgpt.com — sense clau d'API ni facturació addicional.

**El processament per lots farà que marquin el meu compte?**
L'extensió fa servir la teva pròpia sessió iniciada i afegeix retards aleatoris i semblants als humans. Mantén-te dins de límits raonables, deixa retards generosos i evita la concurrència extrema per mantenir un ús natural.

**Quantes indicacions puc posar a la cua alhora?**
No hi ha cap límit estricte a l'extensió — en pots carregar centenars. El rendiment depèn dels límits de freqüència del teu pla i dels retards que configuris.

**Pot generar imatges en massa?**
Sí. Fes servir **De text a imatge** per generar per lots a partir de descripcions, o **D'imatge a imatge** per transformar imatges existents a gran escala.

**Funciona a Edge, Brave o Arc?**
Sí — qualsevol navegador basat en Chromium que admeti extensions de la Chrome Web Store.

**On van les meves indicacions i imatges?**
Tot es queda en local. Consulta **Privadesa i dades** més avall.

---

## 🔒 Privadesa i dades

* **S'executa en local.** Tota la lògica d'automatització s'executa al teu navegador — les teves indicacions mai no passen pels nostres servidors.
* **Sense recollida de contingut.** No emmagatzemem ni transmetem les teves indicacions, imatges ni historial de xat.
* **Configuració només local.** Les preferències viuen a l'emmagatzematge local del teu navegador i se sincronitzen entre les teves pestanyes.

Els detalls complets de privadesa estan publicats a [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Suport i enllaços

* **Lloc web:** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Obtén l'extensió:** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=ca)
* **Informes d'errors:** Fes servir l'enllaç "Informa d'un error" dins de l'extensió.

---

## 📦 Versió

Versió actual: **0.1.0**

---

## 📜 Llicència

Copyright © 2026 ChatGPT Automation. Tots els drets reservats. Aquest programari és propietari; queda prohibida la còpia o redistribució no autoritzada.

---

**Fet per a persones que fan servir ChatGPT a gran escala. Comença a automatitzar a [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
