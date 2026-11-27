# ANISRA — application Android

Le nom affiché sur Android est exactement **ANISRA**.

## Structure web à conserver
- `www/index.html` : l'application HTML complète.
- `www/icon.png` : logo fourni.
- `www/splash.png` : image de démarrage fournie.

Le workflow copie ces deux images dans `assets/`, génère les ressources natives Android avec Capacitor Assets, puis synchronise `www/` dans l'application. Le splash natif se ferme automatiquement après environ 1,8 seconde pour laisser apparaître `www/index.html`.

## Construction
1. Téléverser tous les fichiers et dossiers de ce ZIP à la racine du dépôt GitHub.
2. Vérifier que les chemins `www/index.html`, `www/icon.png` et `www/splash.png` sont exactement ceux-ci.
3. Ouvrir **Actions** et lancer **ANISRA Android**.
4. Télécharger l'artefact `ANISRA-Android-APK`.

Le projet utilise les serveurs HTTPS déjà présents dans le HTML. Les notifications push quand l'application est complètement fermée demandent une configuration Firebase supplémentaire.
