# ANISRA — application Android

Ce dépôt contient la version web actuelle d'ANISRA intégrée dans un projet Capacitor.

## Fichiers
- `www/index.html` : application ANISRA d'origine, avec écran de démarrage ajouté.
- `assets/icon.png` : logo fourni.
- `assets/splash.png` : image de démarrage fournie.
- `capacitor.config.json` : identité Android `com.israelzongwe.anisra`.
- `.github/workflows/android.yml` : génération automatique de l'APK debug.

## Générer l'APK avec GitHub
1. Téléverser le contenu de ce dossier à la racine d'un dépôt GitHub.
2. Ouvrir l'onglet **Actions**.
3. Lancer **Construire ANISRA Android** (ou pousser un commit sur `main`/`master`).
4. À la fin, télécharger l'artefact **ANISRA-Android-APK**.
5. Extraire `app-debug.apk` et l'installer sur Android.

## Important — serveur
L'application utilise les serveurs HTTPS déjà configurés dans `www/index.html` :
- `https://anisra-serveur.onrender.com/`
- `https://israel-ai.onrender.com/`

Le serveur FastAPI ANISRA doit autoriser l'origine Capacitor `https://localhost` dans sa configuration CORS (et les méthodes/headers nécessaires). Si CORS ne l'autorise pas, les requêtes de l'application Android seront bloquées même si le serveur est en ligne.

Cette version encapsule l'interface existante dans une application Android. Les notifications push lorsque l'application est complètement fermée nécessitent encore une intégration native Firebase Cloud Messaging côté Android et serveur ; elles ne sont pas activées par ce premier paquet.
