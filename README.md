# ANISRA — paquet de corrections

Ce paquet contient l'interface ANISRA corrigée, le serveur FastAPI et le workflow Android.

## Contenu
- `www/index.html` : interface de l'application.
- `serveur/main.py` et `serveur/requirements.txt` : code et dépendances du serveur ANISRA (à copier dans le dépôt Render séparé).
- `package.json` et `capacitor.config.json` : configuration Capacitor.
- `assets/icon.png` et `assets/splash.png` : images fournies.
- `.github/workflows/android.yml` : compilation Android, permissions microphone/contacts et plugins natifs Contacts et Téléchargements.
- `package.json` : inclut `lamejs`, utilisé pour convertir réellement les messages vocaux en MP3 dans l’application compilée.

## Mise à jour du serveur Render
1. Ouvrir le dépôt GitHub du serveur ANISRA.
2. Remplacer son fichier `main.py` par `serveur/main.py` de cette archive (renommer en `main.py` à la racine du dépôt serveur).
3. Copier également `serveur/requirements.txt` à la racine du dépôt backend sous le nom `requirements.txt`.
4. Vérifier que Render utilise toujours le même `DATABASE_URL` persistant et le même `ANISRA_SECRET_KEY` qu'avant.
5. Déployer le serveur.

**Important :** ne changez pas `DATABASE_URL` ni `ANISRA_SECRET_KEY` pendant cette mise à jour. Une base de données différente ou une clé différente peut invalider les sessions et faire apparaître « Compte introuvable ». Si l'utilisateur est réellement absent de la base active, le code ne peut pas recréer son compte ni restaurer les messages sans la base de données précédente.

## Mise à jour de l'application Android
1. Remplacer les fichiers du dépôt Android par le contenu de cette archive en conservant exactement la structure des dossiers.
2. Vérifier que `.github/workflows/android.yml` se trouve bien dans ce chemin.
3. Envoyer les changements sur GitHub.
4. Dans Actions, attendre la réussite de « ANISRA Android », puis télécharger l'artefact `ANISRA-Android-APK`.
5. Installer le nouvel APK. Au premier enregistrement vocal, accepter l'autorisation microphone Android.

## Corrections incluses
- Les téléchargements de pièces jointes sont envoyés au gestionnaire de téléchargements Android et apparaissent dans le dossier public `Téléchargements`.
- Le carnet d’adresses Android est accessible via le plugin natif `AnisraContacts`, après demande explicite de l’autorisation Contacts.
- Les pièces jointes affichent une prévisualisation et nécessitent une confirmation avant envoi.
- Les messages vocaux sont enregistrés, visualisés avec une forme d’onde et un compteur, préécoutés, puis convertis en vrai fichier MP3 avant envoi (conversion locale via `lamejs`).
- Les statuts publiés sont immédiatement ajoutés au cache local depuis la réponse du serveur, puis resynchronisés; les dates d’expiration invalides ne font plus disparaître arbitrairement un statut.
- Le champ de saisie tient compte de la hauteur réelle de la fenêtre et de la zone système Android; les cibles tactiles ont des règles adaptées aux petits écrans.
- Les indicateurs d’écriture affichent trois points animés, y compris pendant le traitement d’Israël-AI.
- Le nom local d’un contact peut être personnalisé sur l’appareil sans modifier son profil serveur.
- Les photos de statuts peuvent être enregistrées dans `Téléchargements/ANISRA` via MediaStore sur Android 10+.
- Les statuts expirés sont filtrés à la synchronisation, à l'ouverture et périodiquement dans le cache local.
- Les erreurs HTTP 401 indiquent plus clairement quand la session n'est plus associée à un compte de la base active.
- Le workflow déclare les permissions microphone et enregistre le plugin Android de téléchargement.

## À savoir concernant « Compte introuvable »
Cette erreur vient du serveur lorsqu'un jeton de session désigne un identifiant utilisateur absent de la base actuellement utilisée. La correction affiche un message explicite et évite de confondre ce cas avec un destinataire introuvable. Elle ne restaure pas à elle seule un compte supprimé ou une base Render perdue. Il faut conserver la base persistante et la clé secrète existantes.


## Correction des images Android
- Les fichiers web sont bien places dans `www/icon.png`, `www/splash.png` et `www/index.html`.
- Le workflow copie les deux images vers `assets/`, puis genere les ressources natives Android avec `@capacitor/assets`.
- IMPORTANT : placer le CONTENU de cette archive a la racine du depot GitHub (ne pas laisser un dossier ANISRA_CORRIGE_FIX_IMAGES imbrique).
- Le workflow Android se trouve dans `.github/workflows/android.yml`.


## Limites de validation
Ce paquet a été contrôlé par vérification syntaxique JavaScript et Python et par inspection du workflow. La compilation Android finale doit être exécutée dans GitHub Actions, puis testée sur les téléphones cibles : les autorisations Android et les codecs audio dépendent aussi de la version de WebView de chaque appareil. Les échanges réels entre deux comptes, les notifications en arrière-plan et la réception des messages nécessitent un test avec deux comptes connectés et le serveur Render en ligne.

## Correctifs d'interface — 29 novembre 2026 (révision suivante)
- La fermeture d'une fenêtre de confirmation ne ferme plus la discussion active : le retour d'historique du navigateur consomme maintenant uniquement l'entrée de la fenêtre modale.
- La publication d'un statut devient immédiatement visible comme « publication en cours » sur l'appareil émetteur; la compression photo et l'envoi continuent en arrière-plan. Le statut est confirmé puis synchronisé depuis le serveur.
- Les statuts des autres comptes sont resynchronisés automatiquement toutes les 8 secondes lorsque l'application est au premier plan, et dès le retour de l'application.
- Les pièces jointes apparaissent immédiatement dans la discussion avec un indicateur animé à gauche pendant le transfert; l'état devient envoyé ou échec sans quitter la conversation.
- Les boutons « Envoyer » et « Supprimer » de la préécoute vocale sont disposés verticalement à droite.
- La recherche téléphonique accepte les formats locaux avec zéro initial, les chiffres internationaux et le format +243 pour les numéros locaux de RDC.
- La réception des premiers messages d'un compte inconnu repose sur l'API existante : le serveur ajoute les deux comptes aux contacts lors du premier message et expose toutes les conversations entrantes; le client continue de les synchroniser automatiquement.

La synchronisation des messages reste périodique (environ 4 secondes) et celle des statuts (environ 8 secondes) lorsque l'application est au premier plan. Une notification instantanée en arrière-plan nécessiterait un service push natif et sa configuration serveur; cette archive ne prétend pas ajouter ce service.
