# Zlizz — Atelier de zellige

Application statique HTML/CSS/JavaScript, sans dépendance et sans serveur.

## Lancer en local
Ouvrir `index.html` dans un navigateur moderne.

## Publier sur GitHub Pages
1. Créer un dépôt GitHub (par exemple `zlizz`).
2. Ajouter `index.html` et `favicon.svg` à la racine.
3. Dans **Settings → Pages**, choisir **Deploy from a branch**, branche `main`, dossier `/ (root)`.
4. Enregistrer. Le site sera publié à l'adresse GitHub Pages du dépôt.

## Fonctions
- Génération procédurale de motifs géométriques inspirés des traditions tunisienne, algérienne et marocaine.
- Réglages de géométrie, symétrie, palette, dimensions, complexité, rotation, joints et texture.
- Variations déterministes à partir d'une graine.
- Export PNG, export SVG (image PNG intégrée dans un conteneur SVG), export des paramètres JSON.
- Sauvegarde locale des paramètres via `localStorage` (sur le navigateur et l'appareil utilisés).
- Aucun appel réseau, aucune bibliothèque externe.

## Évolution
Le code est volontairement contenu dans un fichier autonome pour faciliter les premières modifications. Pour une version plus vaste, séparer ensuite le CSS et le JavaScript en `assets/css/` et `assets/js/`, ajouter des familles de pavages mathématiques (girih, zellij 8/10/12 pointes), et proposer des formats vectoriels natifs.
