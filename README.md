# 🎬 Bibliothèque de Docu-Débats — HDJ Santé Mentale

Cette bibliothèque rassemble **36 supports vidéo vérifiés** (2 audités minutés `#01–#02` + 16 PsykoCouac/ARTE Psycho `#03–#18` + 18 ARTE `Unhappy`/`Twist`/`Les idées larges`/`42` `#19–#36` dans le style de la playlist Boulot, sans doublon) et leurs **conducteurs d'animation prêts à l'emploi** pour animer des séances de docu-débat (45 à 60 min) en hôpital de jour en santé mentale (hors cadre ETP formel).

> ⚠️ **Règle de confidentialité (RGPD / secret professionnel) :** ce dossier ne contient **aucune donnée patient** (uniquement des vidéos publiques, des analyses cliniques génériques et des conducteurs d'animation). Le suivi « Déjà proposé » (case à cocher + date) est sauvegardé **uniquement en local dans votre navigateur** (`localStorage`). Ne jamais y enregistrer de comptes-rendus nominatifs ni de notes cliniques de séance.

---

## Structure du dossier

- `index.html` — **Interface web de consultation et d'impression** (fonctionne hors-ligne en double-cliquant dessus, ou en ligne via GitHub Pages). Inclut recherche, filtres par thème, **filtre `À proposer / Déjà proposés`, case à cocher + date + barre de progression**, bouton *« Piocher une séance »* et impression A4 propre.
- `catalogue.js` — Base de données structurée lue automatiquement par `index.html` (même sans serveur ni connexion Internet).
- `fiches/` — 36 fiches individuelles en Markdown (`01_...` à `36_...`) + `_modele_conducteur.md`.

---

## Utilisation rapide avant une séance

1. Ouvrir `index.html` dans votre navigateur (ou ouvrir directement une fiche dans `fiches/`).
2. Choisir une séance par thème, filtrer sur **À proposer**, ou cliquer sur **« Piocher une séance »**.
3. Vérifier l'onglet **Vigilances & Triggers** (et pré-visionner rapidement toute séance marquée *« À pré-visionner »*).
4. Cliquer sur **« Imprimer la fiche A4 »**, puis cocher **✅ Déjà proposé** après la séance.

---

## Ajouter un nouveau docu-débat

Envoyez simplement un lien YouTube à votre assistant (Antigravity) en demandant :
> *« Analyse ce lien YouTube, vérifie sa fiabilité et ajoute-le à ma bibliothèque `docu-debats/`. »*

Chaque ajout créera une nouvelle fiche dans `fiches/` et mettra à jour `catalogue.js` afin qu'elle apparaisse automatiquement dans l'interface `index.html`.
