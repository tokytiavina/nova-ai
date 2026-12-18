# Nova AI — Projet Android Natif (100% Hors-Ligne, Sans API)

Ce dossier contient le code source complet en Kotlin pour obtenir votre fichier **app-debug.apk** avec de vraies permissions Android (Accessibilité, Bulle flottante, Arrière-plan, Clavier, Capture d'écran, SMS, Appels).

## Option A : Générer le vrai .APK sans PC puissant (via GitHub Actions)
Ce projet inclut le workflow `.github/workflows/build-apk.yml`.
1. Créez un dépôt gratuit sur GitHub et importez tous les fichiers de ce dossier ZIP.
2. Ouvrez l'onglet **Actions** sur GitHub et lancez le workflow **Build Nova AI APK**.
3. Téléchargez l'artefact **NovaAI-APK** contenant le fichier réel `app-debug.apk`, puis installez-le sur votre téléphone Android.

## Option B : Compiler en local avec Android Studio
1. Ouvrez **Android Studio** -> **File > Open** sur ce dossier.
2. Attendez la synchronisation Gradle.
3. Cliquez sur **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
