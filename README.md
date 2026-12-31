# 🎬 Bibliothèque de Docu-Débats — HDJ Santé Mentale

Cette bibliothèque rassemble des **supports vidéo vérifiés** et leurs **conducteurs d'animation prêts à l'emploi** pour animer des séances de docu-débat (45 à 60 min) en hôpital de jour en santé mentale (hors cadre ETP formel).

> ⚠️ **Règle de confidentialité (RGPD / secret professionnel) :** ce dossier ne contient **aucune donnée patient** (uniquement des vidéos publiques, des analyses cliniques génériques et des conducteurs d'animation). Ne jamais y enregistrer de comptes-rendus nominatifs ni de notes cliniques de séance.

---

## Structure du dossier

- `index.html` — **Interface web de consultation et d'impression** (fonctionne hors-ligne en double-cliquant dessus, ou en ligne via GitHub Pages). Inclut recherche, filtres par thème, bouton *« Piocher une idée »* et impression A4 propre.
- `catalogue.js` — Base de données structurée lue automatiquement par `index.html` (même sans serveur ni connexion Internet).
- `fiches/` — Fiches individuelles en Markdown (archivage lisible et imprimable) :
  - `_modele_conducteur.md` — Trame type pour ajouter un nouveau docu-débat.
  - `01_peur_du_rejet_psykocouac.md` — *Pourquoi on a peur du rejet ?* (PsykoCouac#33, 11 min 39).
  - `02_affirmation_de_soi_psykocouac.md` — *Affirmation de soi* (PsyKonaissance #7, 11 min 02 — coupure conseillée à 10:02).

---

## Utilisation rapide avant une séance

1. Ouvrir `index.html` dans votre navigateur (ou ouvrir directement une fiche dans `fiches/`).
2. Choisir une séance par thème ou cliquer sur **« Piocher au hasard »**.
3. Vérifier l'onglet **Vigilances & Triggers** face à la composition de votre groupe du jour.
4. Cliquer sur **« Imprimer le conducteur »** pour l'avoir sur table, et préparer la vidéo YouTube en plein écran (piste audio **Français original** + sous-titres FR activés).

---

## Ajouter un nouveau docu-débat

Envoyez simplement un lien YouTube à votre assistant (Antigravity) en demandant :
> *« Analyse ce lien YouTube, vérifie sa fiabilité et ajoute-le à ma bibliothèque `docu-debats/`. »*

Chaque ajout créera une nouvelle fiche dans `fiches/` et mettra à jour `catalogue.js` afin qu'elle apparaisse automatiquement dans l'interface `index.html`.
