# Gala de boxe d'Elbeuf · 19 décembre 2026

Landing page du gala organisé par le Ring Olympique Alain Dessaux (R.O.A.D.), réalisée par ThreeKingStars × DOERZ.
Site statique : `index.html` + `assets/` (images, vidéos, polices hébergées localement). Aucune étape de build.

## Déploiement Hostinger (Git)
hPanel → Avancé → Git → dépôt `https://github.com/visionary237/gala-elbeuf.git`, branche `main`,
racine `public_html` (le dépôt contient déjà le dossier `gala-elbeuf/`) → page servie sur `https://threekingstars.com/gala-elbeuf/`.
Déploiement automatique : copier l'URL du webhook Hostinger dans GitHub → Settings → Webhooks.

## Réglages
Bloc CONFIGURATION en tête du script de `index.html` : billetterie, vendeur, prix constaté, pixel Meta.
Liens balisés : `LIENS-ET-DEPLOIEMENT.md`.
