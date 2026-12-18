# Casse-Briques — Nuit Velours (PWA)

Jeu de casse-briques en thème sombre conçu pour jouer à une main avec le pouce sur smartphone, prêt à être hébergé sur **GitHub Pages** et installé comme une véritable application (PWA).

## Contenu du package
- `index.html` : Le jeu complet (10 niveaux, bonus, sons synthétisés, vibrations, sauvegarde locale).
- `manifest.json` : Configuration de l'application installable (nom, thème sombre, icônes).
- `sw.js` : Service Worker pour l'installation native sur Chrome Android et le mode hors-ligne.
- `icon-192.png` et `icon-512.png` : Icônes officielles (Option 3 « Énergie Cosmique »).
- `icon-maskable-512.png` : Version adaptative avec marge de sécurité pour Android.

## Déploiement sur GitHub Pages
1. Crée un nouveau dépôt public sur GitHub (par exemple `casse-briques`).
2. Décompresse ce ZIP et dépose **tous les fichiers à la racine** du dépôt.
3. Va dans **Settings → Pages → Build and deployment → Deploy from a branch**, choisis `main` (`/root`) et enregistre.
4. Ouvre l'URL générée sur Chrome sur ton smartphone puis appuie sur **Installer l'application** (sur l'écran d'accueil du jeu ou via le menu `⋮`).

## Faire évoluer le jeu plus tard
- Modifie `index.html` sur GitHub : grâce au Service Worker en mode *Network-First*, ton téléphone récupérera la nouvelle version dès qu'il aura internet.
- Si tu changes les icônes ou `manifest.json`, incrémente `CACHE_NAME` dans `sw.js` (`casse-briques-v2`, `v3`, etc.).
