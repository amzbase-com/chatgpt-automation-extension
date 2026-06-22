[![Ajouter à Chrome — gratuit](https://img.shields.io/badge/⬇_Ajouter_à_Chrome-Gratuit-success?style=for-the-badge&logo=googlechrome&logoColor=white)](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fr)

# 🚀 ChatGPT Automation — Prompts par lot & génération d'images en masse pour chatgpt.com

> **Langues:** [English](../README.md) · [简体中文](README_zh.md) · [Español](README_es.md) · [हिन्दी](README_hi.md) · [Português (Brasil)](README_pt-BR.md) · [العربية](README_ar.md) · [Русский](README_ru.md) · [日本語](README_ja.md) · [Deutsch](README_de.md) · **Français** · [한국어](README_ko.md) · [Italiano](README_it.md) · [Bahasa Indonesia](README_id.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [Polski](README_pl.md) · [Nederlands](README_nl.md) · [ไทย](README_th.md) · [繁體中文](README_zh-TW.md) · [Українська](README_uk.md) · [Filipino](README_fil.md) · [Bahasa Melayu](README_ms.md) · [Română](README_ro.md) · [Svenska](README_sv.md) · [Čeština](README_cs.md) · [Ελληνικά](README_el.md) · [Magyar](README_hu.md) · [Dansk](README_da.md) · [Suomi](README_fi.md) · [Slovenčina](README_sk.md) · [Norsk Bokmål](README_nb.md) · [Hrvatski](README_hr.md) · [Català](README_ca.md) · [Kiswahili](README_sw.md) · [Azərbaycan](README_az.md) · [Afrikaans](README_af.md) · [Lietuvių](README_lt.md) · [Latviešu](README_lv.md) · [Eesti](README_et.md) · [isiZulu](README_zu.md) · [Galego](README_gl.md) · [Euskara](README_eu.md) · [Íslenska](README_is.md) · [Gaeilge](README_ga.md) · [Cymraeg](README_cy.md)

**ChatGPT Automation** est une extension Chrome qui transforme [chatgpt.com](https://chatgpt.com) en moteur de traitement par lots sans intervention. Au lieu de coller vos prompts un par un, vous en mettez des dizaines — voire des centaines — en file d'attente : l'extension les soumet automatiquement, contourne les limites de débit, capture chaque réponse et télécharge les résultats. Conçue pour les rédacteurs, marketeurs, prompt engineers et créateurs qui utilisent ChatGPT à grande échelle et en ont assez de surveiller l'onglet.

👉 **Plus d'infos et démos sur [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)**

-----

## ✨ Ce que fait ChatGPT Automation

* **🚀 Traitement de prompts par lots à grande échelle** — Remplissez la file et partez. L'extension gère la soumission, la génération et la collecte de chaque prompt de la liste.
* **💬 Génération de texte en masse** — Enchaînez de nombreux prompts texte, avec un délai configurable entre chacun.
* **🧩 Ingredients-to-Text** — Joignez des images de référence ou des fichiers de composants à *chaque* prompt pour que toutes les générations partagent le même contexte.
* **🖼️ Texte-vers-image par lot** — Transformez une liste de descriptions en un dossier entier d'images en une seule exécution.
* **🔄 Transformations image-vers-image** — Éditez, restylez ou agrandissez des images en masse à partir d'une image source et d'un prompt texte.
* **⚙️ Un panneau de contrôle complet :**
    * **Prompts simultanés** — Traitez plusieurs prompts en parallèle pour réduire le temps total.
    * **Délais aléatoires intelligents** — Espacez les requêtes pour rester sous les limites de débit et paraître naturel.
    * **Téléchargement automatique** — Enregistrez chaque résultat terminé sur le disque sans cliquer.
    * **Renommage automatique** — Gardez vos sorties ordonnées avec des noms de fichiers prévisibles.
    * **Enregistrer dans un dossier** — Dirigez les téléchargements de chaque projet vers son propre sous-dossier nommé.
* **🎭 Ajout automatique d'images de personnage** — Associez et joignez automatiquement les fichiers image aux noms de personnages présents dans vos prompts.
* **📊 Tableau de bord de file en direct** — Suivez l'avancement, les prompts actifs et le statut dans le panneau latéral, en temps réel.
* **🔧 Récupération d'erreur en un clic** — Réinitialisez une génération bloquée ou en échec sans relancer tout le lot.
* **💳 Suivi de l'usage et du forfait** — Connectez-vous pour voir votre forfait et l'usage quotidien de prompts en un coup d'œil.
* **🌐 Sept langues d'interface** — English, 中文, 한국어, 日本語, Deutsch, Français, Русский.

-----

## 📥 Installation

### Depuis le Chrome Web Store (recommandé)
1. Ouvrez la [page ChatGPT Automation](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fr) sur le Chrome Web Store.
2. Cliquez sur **Ajouter à Chrome**, puis confirmez.
3. Épinglez l'extension à la barre d'outils pour l'avoir toujours à portée de clic.

Fonctionne dans tous les navigateurs basés sur Chromium — Chrome, Edge, Brave, Arc, Opera.

-----

## 📖 Démarrage rapide

1. **Ouvrez ChatGPT.** Allez sur [chatgpt.com](https://chatgpt.com) et vérifiez que vous êtes connecté. L'extension ne s'active que sur les pages ChatGPT.
2. **Lancez le panneau latéral.** Cliquez sur l'icône ChatGPT Automation dans la barre d'outils.
3. **Réglez les options de lot** dans l'onglet **Control** :
   * **Prompts simultanés** — combien s'exécutent en même temps.
   * **Délai de prompt** — temps d'attente entre les envois.
   * **Enregistrer dans un dossier** — sous-dossier des téléchargements de ce projet.
   * **Renommage automatique** — activer/désactiver le renommage automatique.
4. **Choisissez un mode** — Traitement de texte, Ingredients-to-Text, Texte-vers-image ou Image-vers-image.
5. **Collez vos prompts et cliquez sur Run.** La file prend le relais.

-----

### 1. Mode Traitement de texte (Text Processing)

Générez un lot de textes — e-mails, résumés, descriptions, scripts.

1. Choisissez **Traitement de texte**.
2. Saisissez les prompts dans le champ, en séparant chacun par une **ligne vide**.
3. Ou cliquez sur **importer un fichier .txt** pour charger une liste depuis un fichier texte.
4. Appuyez sur **Run**.

**Exemple :**
```
Rédige un e-mail de relance amical à un prospect resté silencieux après une démo.

Transforme ces notes de version en un changelog de 3 phrases pour des utilisateurs non techniques.

Écris 5 accroches publicitaires percutantes pour une extension Chrome de productivité.
```

---

### 2. Mode Ingredients-to-Text

Traitez le même ensemble d'images ou de fichiers avec chaque prompt — parfait pour décrire des produits, analyser des captures d'écran ou légender une série.

1. Choisissez **Ingredients-to-Text**.
2. Importez les images ou fichiers de composants à inclure.
3. Saisissez vos prompts (ligne vide entre chacun). Chaque prompt s'exécute *avec* les entrées importées.
4. Activez éventuellement **Ajouter automatiquement les images de personnage** pour joindre les fichiers dont le nom correspond aux personnages du prompt.
5. Dans **Paramètres**, réglez le **nombre max. d'images en entrée par prompt** (1–3).
6. Appuyez sur **Run**.

---

### 3. Mode Texte-vers-image (Text-to-Image)

Générez de nombreuses images à partir de nombreuses descriptions en un seul lot.

1. Choisissez **Texte-vers-image**.
2. Écrivez une description d'image par bloc, séparées par des lignes vides.
3. Choisissez votre **modèle d'image** dans les Paramètres.
4. Appuyez sur **Run**.

**Exemple :**
```
Une photo produit minimaliste d'un mug en céramique sur un comptoir en marbre, douce lumière matinale.

Une illustration isométrique d'un bureau à domicile chaleureux, avec plantes et tons de bois chauds.

Une icône d'application au design plat et audacieux : une fusée dans un carré arrondi, fond dégradé.
```

---

### 4. Mode Image-vers-image (Image-to-Image)

Transformez un ensemble d'images sources avec un prompt directeur — restyler, améliorer, remixer.

1. Choisissez **Image-vers-image**.
2. Importez les images sources.
3. Saisissez vos prompts (ligne vide entre chacun).
4. Activez éventuellement **Ajouter automatiquement les images de personnage** pour la correspondance par nom de fichier.
5. Dans **Paramètres**, réglez le **nombre max. d'images en entrée par prompt** (1–10).
6. Appuyez sur **Run**.

---

## ⚙️ Référence des paramètres

Ouvrez l'onglet **Paramètres** pour ajuster le comportement de ChatGPT Automation.

| Paramètre | Rôle |
| :--- | :--- |
| **Mode par défaut** | Le mode ouvert au lancement du panneau. |
| **Sorties par prompt (texte)** | Nombre de réponses texte par prompt (1–4). |
| **Sorties par prompt (image)** | Nombre d'images par prompt (1–50). |
| **Prompts simultanés** | Nombre de prompts exécutés en parallèle (1–6). |
| **Délai aléatoire** | Attente aléatoire avant le prompt suivant. |
| **Modèle de texte** | Le modèle texte utilisé par ChatGPT. |
| **Modèle d'image** | Le modèle utilisé pour le texte-vers-image. |
| **Mode de prompt par défaut** | Nouveau chat ou Concat (fusionner avec le prompt suivant). Le dernier prompt utilise toujours Nouveau chat. |
| **Mode d'image par défaut** | Nouvelle image ou Dernière image (continuer depuis la sortie précédente). |
| **Max. images en entrée (Ingredients)** | Images jointes par prompt en mode Ingredients (1–3). |
| **Max. images en entrée (Image-vers-image)** | Images sources par prompt en mode Image-vers-image (1–10). |
| **Nombre max. de tentatives en cas d'échec** | Nombre de réessais si une génération échoue (1–20). |
| **Téléchargement auto (texte)** | Si le texte terminé est enregistré automatiquement. |
| **Qualité de téléchargement auto (image)** | Désactivé, ou enregistrer en qualité 1K. |
| **Langue** | English, 中文, 한국어, 日本語, Deutsch, Français, Русский. |

---

## 💡 Conseils pour de meilleurs lots

1. **Commencez prudemment.** Démarrez avec 1 prompt simultané et un délai généreux, puis augmentez selon ce que votre compte tolère.
2. **Contournez les limites avec les délais.** En cas de limite, augmentez d'abord le **délai aléatoire** avant de réduire la simultanéité.
3. **Soyez précis dans les prompts.** Des instructions détaillées donnent des lots meilleurs et plus cohérents — les prompts vagues gaspillent des exécutions.
4. **Une ligne vide = un prompt.** Séparez toujours les prompts par une ligne vide claire pour que la file les découpe correctement.
5. **Organisez par projet.** Utilisez **Enregistrer dans un dossier** pour que chaque lot atterrisse dans un répertoire nommé.
6. **Nommez les images d'après les personnages.** Les fichiers comme `hero.png` ou `villain.jpg` se joignent automatiquement quand **Ajouter automatiquement les images de personnage** est activé.
7. **Chaînez avec Concat.** Le mode *Concat* tisse plusieurs prompts en une seule conversation qui se construit.
8. **Chaînez les images avec Dernière image.** En Image-vers-image, *Dernière image* renvoie chaque sortie dans le prompt suivant.
9. **Récupérez vite.** Si une exécution se bloque, appuyez sur **Corriger l'erreur** au lieu de relancer toute la file.

---

## 🔧 Dépannage

| Problème | Solution |
| :--- | :--- |
| **L'extension ne s'active pas** | Vérifiez que vous êtes sur [chatgpt.com](https://chatgpt.com) et rafraîchissez la page (Ctrl/Cmd+R). |
| **Les générations échouent en boucle** | ChatGPT est peut-être surchargé. L'extension réessaie automatiquement selon **Nombre max. de tentatives** ; utilisez **Corriger l'erreur** pour récupérer manuellement. |
| **Les téléchargements ne s'enregistrent pas** | Dans les paramètres Chrome, **désactivez** « Demander où enregistrer chaque fichier avant de le télécharger ». |
| **Connexion demandée** | Connectez-vous à votre compte ChatGPT dans le même navigateur. |
| **Erreur de connexion** | Rafraîchissez l'onglet ChatGPT. Si le problème persiste, désactivez puis réactivez l'extension. |

---

## ❓ Foire aux questions

**ChatGPT Automation est-il gratuit ?**
Oui — installation gratuite depuis le Chrome Web Store. Détails à jour sur [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

**Ai-je besoin d'une clé API OpenAI ?**
Non. ChatGPT Automation fonctionne directement par-dessus votre session chatgpt.com habituelle — aucune clé API, aucune facturation supplémentaire.

**Le traitement par lots peut-il faire signaler mon compte ?**
L'extension utilise votre propre session connectée et ajoute des délais aléatoires d'apparence humaine. Restez dans des limites raisonnables, gardez des délais généreux et évitez une simultanéité extrême pour que l'usage reste naturel.

**Combien de prompts puis-je mettre en file à la fois ?**
L'extension n'impose pas de limite stricte — des centaines sont chargeables. Le débit dépend des limites de votre forfait et des délais réglés.

**Peut-elle générer des images en masse ?**
Oui. Utilisez **Texte-vers-image** pour générer par lot à partir de descriptions, ou **Image-vers-image** pour transformer des images existantes à grande échelle.

**Fonctionne-t-elle dans Edge, Brave ou Arc ?**
Oui — tout navigateur basé sur Chromium prenant en charge les extensions du Chrome Web Store.

**Où vont mes prompts et mes images ?**
Tout reste local. Voir **Confidentialité & données** ci-dessous.

---

## 🔒 Confidentialité & données

* **Exécution locale.** Toute la logique d'automatisation s'exécute dans votre navigateur — vos prompts ne passent jamais par nos serveurs.
* **Aucune collecte de contenu.** Nous ne stockons ni ne transmettons vos prompts, images ou historiques de conversation.
* **Paramètres locaux uniquement.** Les préférences résident dans le stockage local du navigateur et se synchronisent entre vos onglets.

Les détails complets de confidentialité sont publiés sur [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).

---

## 📞 Support & liens

* **Site web :** [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension)
* **Obtenir l'extension :** [Chrome Web Store](https://github.com/amzbase-com/chatgpt-automation-extension?hl=fr)
* **Signaler un bug :** Utilisez le lien « Signaler un bug » dans l'extension.

---

## 📦 Version

Version actuelle : **0.1.0**

---

## 📜 Licence

Copyright © 2026 ChatGPT Automation. Tous droits réservés. Ce logiciel est propriétaire ; toute copie ou redistribution non autorisée est interdite.

---

**Conçu pour celles et ceux qui utilisent ChatGPT à grande échelle. Commencez à automatiser sur [https://github.com/amzbase-com/chatgpt-automation-extension](https://github.com/amzbase-com/chatgpt-automation-extension).**
