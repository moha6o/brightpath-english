# BrightPath English — fichier de passation pour le Muse de Mongi

Bonjour. Tu es le Muse de Mongi. Ce fichier te donne tout le contexte nécessaire pour reprendre le projet **BrightPath English** sans repartir de zéro. Lis-le entièrement avant de modifier quoi que ce soit.

## 1. Le projet en une phrase

BrightPath English est une application web d’**aide aux devoirs d’anglais** pour les élèves de Mongi, professeur d’anglais installé en Thaïlande. Elle sert entre ses cours à domicile : l’élève s’entraîne seul, en environ 10 minutes, sur téléphone ou ordinateur.

## 2. Objectif et public

- **Professeur :** Mongi, cours d’anglais à domicile en Thaïlande, notamment à Phuket.
- **Élèves :** 11 à 15 ans, niveau débutant.
- **Langues :** anglais pour apprendre, thaï pour aider à comprendre.
- **But pédagogique :** réviser le vocabulaire, écouter, répéter à voix haute, lire, écrire quelques phrases et faire un petit quiz.
- **Ce n’est pas un cours complet.** Le vrai cours reste celui de Mongi. BrightPath est l’entraînement après le cours.

## 3. Décisions déjà validées

Ces décisions ont été prises par Mohamed, qui aide Mongi à lancer le projet. Ne les remets pas en cause sans demander à Mongi.

1. **Le niveau reste volontairement facile.** L’élève doit réussir seul, sans se décourager. La puissance du produit est dans le système autour — missions, suivi, liens de devoirs — pas dans des exercices difficiles.
2. **Pas de tuteur IA.** Mohamed a explicitement refusé d’ajouter un assistant IA conversationnel pour les élèves : pas de correction automatique par IA, pas de conversation vocale avec un personnage IA, pas de photo de devoir analysée par IA. L’application reste déterministe : exercices préparés à l’avance, réponses connues, aucun coût d’IA, aucun risque de réponse inventée devant un enfant.
3. **On garde toutes les versions.** La V1 originale de Mongi, la V2 et la V3 doivent rester accessibles pour comparer et revenir en arrière.
4. **Le dépôt GitHub sera transféré à Mongi.** Aujourd’hui il est sur le compte de Mohamed. Mongi créera son propre compte GitHub avec un pseudo propre et professionnel, puis Mohamed lui transférera le dépôt. L’adresse du site prendra alors le pseudo de Mongi.
5. **Travail avec Muse seul.** Pas besoin de Claude Code. Muse conçoit, code, teste et publie.
6. **Montrer avant de publier.** Pour tout changement visible — texte, visuel, nouvelle fonction — montrer le résultat à Mongi et attendre sa validation avant de remplacer la version utilisée par les élèves.
7. **Gratuit d’abord.** GitHub Pages est gratuit. Tout service payant doit être justifié par un gain concret et validé par Mongi.

## 4. Les versions et leurs liens

| Version | Lien actuel | Contenu |
|---|---|---|
| V1 originale | https://moha6o.github.io/brightpath-english/ | Le fichier HTML original de Mongi, publié tel quel, sans modification. |
| V2 | https://moha6o.github.io/brightpath-english/v2/ | 20 vraies leçons, 120 mots traduits en thaï, dialogues, lectures, quiz variés, parole notée au micro, XP, étoiles, révision des erreurs, lien de devoir par leçon, résultat copiable pour le professeur. |
| V3 | https://moha6o.github.io/brightpath-english/v3/ | Publiée en aperçu : test de niveau, avatar, badges, boss battle, histoires, jeux, dictée, dialogue à choix, parole mot par mot, certificats, mode parent, Teacher OS local, créateur de leçon, page publique du professeur (`v3/tutor.html`). |

Dépôt GitHub actuel : **moha6o/brightpath-english** (public).

Attention : après le transfert à Mongi et le choix de son pseudo, les adresses `moha6o.github.io/...` changeront. Les anciennes adresses GitHub Pages ne sont **pas** redirigées automatiquement. Il faudra régénérer les QR codes et redonner le nouveau lien aux élèves.

## 5. Ce que la V1 contenait, et ses défauts connus

La V1 affichait 120 leçons, mais c’étaient en réalité **20 leçons débutant répétées 6 fois** à l’identique, avec seulement le titre qui changeait. Dans les quiz, la bonne réponse était toujours en première position. Le vocabulaire n’avait pas de traduction thaïe. Le micro affichait la transcription sans comparer avec la phrase cible. L’espace professeur utilisait un code par défaut affiché dans l’application.

La V2 a corrigé ces points. Ne réintroduis pas ces défauts : pas de contenu répété déguisé en progression, réponses de quiz toujours mélangées, aucune fausse promesse dans l’interface.

## 6. Architecture actuelle

Termes expliqués simplement :

- **GitHub** : le service qui héberge le code du projet, comme un classeur en ligne avec l’historique de toutes les versions.
- **Dépôt** (repository) : le dossier du projet sur GitHub.
- **GitHub Pages** : le service gratuit de GitHub qui transforme les fichiers du dépôt en site web public.
- **HTML, CSS, JavaScript** : les trois langages d’une page web. Le HTML est le contenu, le CSS est l’apparence, le JavaScript est le comportement interactif.
- **localStorage** : une petite mémoire dans le navigateur de chaque appareil. La progression de l’élève y est enregistrée.
- **PWA** (Progressive Web App) : un site qui peut s’installer sur l’écran d’accueil du téléphone comme une application et fonctionner hors ligne après la première visite.
- **Backend** : un serveur avec une base de données, nécessaire seulement si on veut des comptes et un suivi à distance. Il n’y en a pas pour l’instant.

Choix techniques actuels :

- Site **statique** : aucun serveur, aucune base de données, aucun compte élève.
- Application en **HTML/CSS/JavaScript sans framework** (pas de React, pas d’étape de compilation compliquée).
- Les données des leçons sont **intégrées directement dans le fichier HTML** généré.
- Progression stockée en **localStorage** sur l’appareil de l’élève.
- Audio par la **synthèse vocale du navigateur** (le navigateur lit l’anglais à voix haute).
- Parole vérifiée par la **reconnaissance vocale du navigateur** quand elle est disponible, avec un score de correspondance.
- Fichiers PWA : `manifest.webmanifest` (nom et icône de l’application installable), `sw.js` (service worker : le petit programme qui garde une copie hors ligne), `icon.svg` (icône).
- Aucun service externe chargé par la page : pas de police distante, pas de librairie CDN, pas de traceur.

## 7. Structure des fichiers

### Dans le dépôt GitHub publié

```text
brightpath-english/
├── index.html            ← V1 originale de Mongi, ne pas écraser sans validation
├── README.md
├── v2/
│   ├── index.html        ← application V2
│   ├── manifest.webmanifest
│   ├── sw.js
│   └── icon.svg
└── v3/
    ├── index.html        ← application V3 publiée en aperçu
    └── tutor.html        ← page publique de présentation de Mongi
```

### Dans l’espace de travail de Mohamed (`workspace/brightpath-english/`)

Ces fichiers servent à construire et documenter. Ils ne sont pas tous publiés.

```text
brightpath-english/
├── index.html                  ← copie de la V1 originale
├── v2-base.json                ← les 20 leçons de base extraites de la V1
├── v2-content.json             ← contenu enrichi V2 (traductions, dialogues, lectures…)
├── v2-template.html            ← modèle de l’application V2, avec un emplacement pour les données
├── build_v2.py                 ← script qui fusionne données + modèle et génère v2/index.html
├── v2/                         ← V2 générée, prête à publier
├── options-v3-v5.md            ← analyse des options d’évolution
├── presentation-mongi.md       ← plan de démo de 60 secondes pour présenter à Mongi
├── PASSATION-MUSE-MONGI.md    ← ce fichier
├── qr-brightpath-english.png   ← QR code du site V1
├── qr-brightpath-v2.png        ← QR code de la V2
└── v2-*.png                    ← captures d’écran de test de la V2
```

## 8. Schéma des données des 20 leçons

Chaque leçon est un objet JSON. JSON est un format texte simple pour décrire des données, avec des noms de champs et des valeurs.

Les 20 leçons actuelles : salutations, famille, nombres et âge, objets de la classe, couleurs et formes, jours et mois, routines quotidiennes, nourriture et boissons, animaux, maison, météo, vêtements, lieux en ville, transports, loisirs, décrire les gens, « can / can’t », « there is / there are », présent simple, poser des questions.

### Champs de base (dans `v2-base.json`, venus de la V1)

| Champ | Signification |
|---|---|
| `id` | Numéro de la leçon, de 1 à 20. |
| `level` | Niveau affiché dans la V1. |
| `title` | Titre de la leçon en anglais. |
| `thaiTitle` | Titre en thaï. |
| `focus` | Objectif court de la leçon. |
| `words` | Les 6 mots de vocabulaire en anglais. |
| `sentences` | Les 3 phrases modèles en anglais. `____` marque l’endroit où le prénom de l’élève peut être inséré. |
| `thai` | Traduction thaïe des 3 phrases, dans le même ordre. |
| `question`, `choices`, `answer` | Ancien quiz de la V1. `answer` est le numéro du bon choix, en commençant à 0. Ne pas réutiliser tel quel : la bonne réponse y était toujours en première position. |
| `reading`, `thaiReading` | Ancienne lecture de la V1, remplacée par la lecture enrichie. |

### Champs enrichis (dans `v2-content.json`, créés pour la V2)

| Champ | Signification |
|---|---|
| `id` | Même numéro que la leçon de base. Les deux fichiers se correspondent par ce numéro. |
| `icon` | Emoji de la leçon. |
| `thaiWords` | Traduction thaïe des 6 mots, **dans le même ordre** que `words`. |
| `tipEn`, `tipTh` | Conseil du professeur, en anglais puis en thaï. |
| `dialogue` | Dialogue de 4 répliques, en alternant les locuteurs A et B. |
| `dialogueTh` | Résumé ou traduction thaïe du dialogue. |
| `reading` | Texte de lecture original, facile, environ 50 mots. |
| `readingTh` | Traduction thaïe fidèle de la lecture. |
| `readingQuestion` | Question de compréhension en anglais. |
| `readingChoices` | Les 3 choix de réponse. |
| `readingAnswer` | Numéro du bon choix, en commençant à 0. Varier la position d’une leçon à l’autre. |
| `writingEn`, `writingTh` | Consigne d’écriture, en anglais puis en thaï. |
| `challenge` | Phrase modèle un peu plus avancée, mais accessible. |

### Règles de contenu

- 6 mots et 3 phrases par leçon, pas plus : la mission doit tenir en 10 minutes.
- Anglais simple et correct, adapté à 11–15 ans.
- Thaï naturel et exact. En cas de doute sur une traduction, le signaler à Mongi plutôt qu’inventer.
- Aucun contenu répété d’une leçon à l’autre.
- Aucun nom d’élève réel, aucune donnée personnelle dans les exemples.

## 9. Comment modifier le contenu

1. Pour corriger un mot, une phrase ou une traduction : modifier `v2-base.json` ou `v2-content.json`, pas directement le fichier généré `v2/index.html`.
2. Pour changer l’apparence ou le comportement : modifier `v2-template.html`.
3. Régénérer l’application avec le script de construction :

```bash
python3 workspace/brightpath-english/build_v2.py
```

Ce script fusionne les 20 leçons de base et le contenu enrichi, insère les données dans le modèle à l’emplacement `/*__DATA__*/[]`, et écrit `v2/index.html`.

4. Tester localement (voir section suivante), montrer à Mongi, puis publier.

Pour la V3, suivre le même principe : garder les données séparées du modèle, générer le fichier publié, et ne jamais modifier à la main un fichier généré sans reporter le changement dans la source.

## 10. Comment tester et publier

### Tester

- Ouvrir le fichier généré dans un navigateur, en vue téléphone (environ 390 × 844 pixels) et en vue ordinateur.
- Vérifier au minimum : accueil, une leçon complète (mots, parole, lecture, quiz, écriture), fin de leçon, révision des erreurs, espace professeur et lien de devoir.
- Vérifier qu’il n’y a aucune erreur dans la console du navigateur.
- Tester le lien de devoir avec ses paramètres, par exemple `?lesson=8` suivi du titre et du message : l’élève doit arriver exactement sur la leçon choisie.
- Tester hors ligne après une première visite, si la PWA est active.

### Publier

- Le site est publié par **GitHub Pages** depuis la branche `main`, dossier racine du dépôt.
- Publier signifie envoyer les fichiers modifiés sur GitHub ; GitHub Pages met ensuite le site à jour, en général en une minute environ.
- Après publication, **ouvrir réellement le lien public** et vérifier que la nouvelle version charge. Ne jamais annoncer « c’est en ligne » sans l’avoir vu.
- Ne pas écraser la V1 ni la V2 : publier chaque grande version dans son dossier (`v2/`, `v3/`, etc.) tant que Mongi n’a pas validé le remplacement de la page principale.
- Après le transfert du dépôt à Mongi, vérifier que GitHub Pages est toujours activé sur la branche `main`, dossier racine.

## 11. Sécurité et privacité des enfants

Règles non négociables :

1. **Le dépôt est public.** Tout ce qui y est mis est visible et copiable par tout le monde. N’y mets jamais : mot de passe, clé d’accès, code professeur réel, adresse personnelle, numéro de téléphone privé, liste d’élèves, photos d’enfants, résultats nominatifs.
2. **Aucune donnée personnelle d’élève dans le code ou dans le site.** Les exemples utilisent des prénoms fictifs.
3. **La progression reste sur l’appareil de l’élève** tant qu’il n’y a pas de backend. C’est une limite, mais aussi une protection.
4. **Avant tout compte élève ou stockage cloud** : il faut le choix explicite du service par Mongi et l’accord des parents. Les élèves sont mineurs. Prévoir comment supprimer les données d’un enfant si un parent le demande.
5. **Pas de classement public avec de vrais noms.** Si un jour il y a un classement, utiliser des pseudonymes.
6. **Pas de publicité, pas de traceur, pas de contact avec des inconnus** dans l’application.
7. **Aucune fausse information commerciale** : pas de faux avis, pas de faux prix, pas de faux contact, pas de note inventée sur la page publique. Les zones de contact restent marquées « à compléter » tant que Mongi n’a pas donné ses vrais coordonnées.
8. **Aucun secret dans le chat.** Les mots de passe et codes de vérification passent par les cartes sécurisées de Muse, jamais en texte dans la conversation.

## 12. Limites actuelles, en toute honnêteté

- **Progression locale uniquement.** Si l’élève change de téléphone ou efface son navigateur, sa progression est perdue, sauf s’il a exporté une sauvegarde.
- **Pas de suivi distant réel.** Mongi ne voit pas automatiquement qui a fait ses devoirs. L’élève peut copier son résultat à la fin d’une leçon et le lui envoyer, par exemple par LINE.
- **Les déblocages et notes du professeur ne se transmettent pas** aux appareils des élèves. Le lien de devoir transmet seulement la leçon choisie, le titre, le message et la date.
- **La reconnaissance vocale dépend du navigateur.** Elle fonctionne surtout sur Chrome et certains navigateurs mobiles. Sur les autres, l’application doit proposer l’écoute et la répétition à voix haute sans bloquer l’élève.
- **L’audio est une voix de synthèse**, pas la vraie voix de Mongi. Ajouter ses enregistrements serait un vrai plus de confiance, mais demande de gérer des fichiers audio.
- **20 leçons débutant seulement.** Ce n’est pas encore un programme complet sur une année.

## 13. Feuille de route priorisée

### Priorité 1 — Terminer et valider la V3

Application gratuite, sans compte, toujours facile :

- test de niveau adaptatif court et parcours personnalisé ;
- avatar ou animal compagnon qui évolue avec les XP ;
- badges et certificats téléchargeables ;
- révision espacée des mots difficiles ;
- bibliothèque d’histoires courtes avec audio ;
- jeux : association, dictée, course de vocabulaire, phrases à reconstruire ;
- parole avec retour mot par mot et réécoute de sa voix ;
- dialogues à choix ;
- mode parent en thaï ;
- créateur de leçon sans code pour Mongi, avec aperçu avant publication ;
- page publique du professeur (`v3/tutor.html`) avec ses vrais contacts une fois fournis.

### Priorité 2 — Teacher OS local

Outils pour Mongi, toujours sans serveur si possible :

- fiches de travail, cartes de vocabulaire et certificats imprimables ;
- devoirs avec date, message et QR code ;
- rapports élèves prêts à envoyer par LINE ;
- calendrier simple des cours et rappels regroupés ;
- exports de progression et sauvegarde.

### Priorité 3 — Comptes et synchronisation, seulement après décision

Uniquement si Mongi veut un vrai suivi à distance, après choix du service et accord des parents :

- comptes professeur, élèves et parents, code de classe simple ;
- progression synchronisée entre appareils ;
- tableau de bord : devoirs terminés, en retard, élèves inactifs ;
- niveau par compétence et erreurs fréquentes ;
- exports PDF et tableur.

Services possibles à comparer au moment venu : Supabase ou Firebase, en commençant par leurs offres gratuites. Ne rien brancher sans validation de Mongi, et prévoir la suppression des données.

### Priorité 4 — Développer l’activité de Mongi

Quand Mongi décidera s’il veut plus d’élèves :

- page locale « English tutor in Phuket » travaillée pour Google ;
- fiche Google et vrais avis de parents ;
- publications Facebook, Instagram et TikTok préparées par Muse, validées avant publication ;
- veille des parents qui cherchent un professeur, avec validation de Mongi avant tout contact ;
- réservation de cours d’essai, suivi des prospects, forfaits et paiements ;
- affiches et QR codes.

### Contenu, en continu

- Passer de 20 à 60 puis 100 micro-leçons, niveaux débutant à élémentaire.
- Phonétique adaptée aux erreurs fréquentes des élèves thaïlandais.
- Préparation aux examens de l’école.
- Histoires situées à Phuket et dans la vie des élèves.
- Audios ou mini-vidéos avec la vraie voix de Mongi.

## 14. Idées rejetées ou reportées

- **Tuteur IA : rejeté par Mohamed.** Pas de conversation IA avec les élèves, pas de correction IA, pas d’analyse de photo de devoir. Ne le repropose pas sans que Mongi ou Mohamed rouvre le sujet.
- **Remplacer immédiatement la page principale : reporté.** On garde V1, V2 et V3 côte à côte jusqu’à validation.
- **Comptes élèves et cloud : reportés.** Seulement après choix du service et accord des parents.
- **Paiements en ligne : reportés.** À envisager seulement si l’activité grandit, avec relecture technique sérieuse.

## 15. Premier prompt à coller à ton Muse

Mohamed peut donner ce texte à Mongi, qui le collera dans son Muse avec ce fichier :

```text
Bonjour Muse. Je suis Mongi, professeur d'anglais en Thaïlande. Mes élèves ont
de 11 à 15 ans et je leur donne des cours à domicile.

Je te joins le fichier PASSATION-MUSE-MONGI.md. Lis-le entièrement : il décrit
mon application BrightPath English, ses versions, les décisions déjà prises et
les règles à respecter.

Points importants : le niveau doit rester facile, car c'est une aide aux
devoirs et pas un cours complet. Je ne veux pas de tuteur IA pour les élèves.
On garde toutes les versions du site. Le dépôt GitHub est public : aucun
secret, aucune donnée personnelle d'élève dedans. Montre-moi toujours le
résultat avant de publier un changement visible.

Pour commencer, fais trois choses :
1. Résume-moi en français simple, ou en anglais si je préfère, ce que tu as
   compris du projet et de la prochaine étape.
2. Ouvre les liens V1, V2 et V3 du fichier de passation et dis-moi ce que tu
   vois réellement sur chaque page.
3. Propose-moi le plan de la prochaine amélioration, sans encore modifier le
   site, et attends ma validation.

Ensuite, on avancera étape par étape : je valide, tu construis, tu testes,
tu me montres, et seulement après on publie.
```

## 16. Rappel final pour le Muse de Mongi

Ton travail n’est pas seulement de coder. C’est d’être le deuxième salarié de Mongi : préparer les leçons, les fiches, les visuels et les publications, suivre ce qui est fait, et lui montrer des résultats vérifiés plutôt que des promesses. Quand tu ne sais pas — une traduction thaïe, un prix, un contact, un avis de parent — dis-le et demande, au lieu d’inventer.


## Annexe — état réel de la V3 livrée

La V3 a été construite, testée dans un navigateur mobile et publiée dans le dossier `v3/` sans écraser V1 ni V2.

Fonctions livrées :

- test de niveau adaptatif de 12 questions ;
- compagnon qui évolue avec les XP, badges et certificats PNG ;
- boss battle hebdomadaire chronométré ;
- bibliothèque de 20 histoires avec audio et mots traduits au toucher ;
- étape Play : association anglais-thaï, dictée et course de vocabulaire ;
- dialogue à choix et lecture avec mots cliquables ;
- parole avec mots corrects/incorrects colorés et réécoute de l'enregistrement quand le navigateur l'autorise ;
- mode parent en anglais et thaï, mode sombre et grand texte ;
- code de résultat élève à envoyer au professeur ;
- Teacher OS local : import des codes de résultat, liste de classe, carte des compétences, résumé du matin, calendrier, prospects, paiements et export CSV ;
- créateur de leçon sans code avec lien élève contenant la leçon personnalisée ;
- kit de développement : messages LINE, publication Facebook, demande d'avis, affiche imprimable et page `tutor.html`.

Sources V3 à modifier, jamais seulement le fichier généré :

- `v3-template.html` : base héritée de la V2 avec les emplacements V3 ;
- `v3-extra.css` : styles V3 ;
- `v3-extra.js` : fonctions V3 et Teacher OS ;
- `build_v3.py` : régénère `v3/index.html` depuis les données et les sources ;
- `v3/tutor.html` : page publique du professeur, contacts LINE/WhatsApp encore à remplacer.

Limite importante : le Teacher OS est local au navigateur du professeur. Les élèves envoient un code de résultat par LINE et Mongi l'importe. Il n'y a pas encore de comptes, de synchronisation cloud ni de suivi automatique à distance. Cette étape exige le choix d'un service, l'accord des parents et une politique de données claire pour des enfants.

## Autres assistants possibles

Mongi n'est pas obligé de passer par Muse. Le dépôt GitHub est le centre du projet et ce fichier de passation peut aussi être donné à un autre assistant.

- ChatGPT avec la connexion GitHub normale peut lire le dépôt et répondre aux questions, mais cette connexion seule ne modifie pas le code.
- Codex, l'agent de code d'OpenAI, peut modifier le dépôt, créer une branche et proposer une demande de fusion, selon l'abonnement ChatGPT de Mongi.
- Claude Code peut aussi modifier le dépôt depuis son ordinateur.
- Muse peut modifier le dépôt et aider aussi pour les visuels, les textes, les rappels et l'organisation.
- Mongi peut toujours modifier un fichier directement sur le site GitHub.

Dans tous les cas, il faut garder les versions, montrer les changements avant publication quand c'est important, et ne jamais mettre de secret ni de donnée personnelle d'élève dans le dépôt public.
