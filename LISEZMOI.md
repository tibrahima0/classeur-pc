# Classeur PC : obtenir l'application Android (fichier APK)

Ce dossier contient tout ce qu'il faut pour que GitHub (un service gratuit) fabrique le fichier APK de l'application à votre place. Vous n'installez rien sur l'ordinateur. Comptez environ 30 minutes la première fois.

L'application fonctionne ensuite **sans internet**.

## Ce que contient le dossier

- `www/index.html` : l'application (le classeur de cours).
- `package.json`, `package-lock.json`, `capacitor.config.json` : la configuration.
- `resources/` : l'icône et les écrans de démarrage.
- `debug.keystore` : une clé qui permet de mettre à jour l'application plus tard sans la désinstaller.
- `workflow-android.yml` : les consignes de fabrication de l'APK. Vous en copierez le contenu à l'étape 4.

## Étape 1 : créer un dépôt (un espace de stockage) sur GitHub

1. Connectez-vous sur github.com.
2. Cliquez sur le bouton **+** en haut à droite, puis **New repository**.
3. Dans **Repository name**, écrivez `classeur-pc`.
4. Choisissez **Public**.
5. Ne cochez aucune case (pas de README).
6. Cliquez sur **Create repository**.

## Étape 2 : envoyer les fichiers

1. Sur la page du dépôt vide, cliquez sur le lien **uploading an existing file**.
2. Ouvrez le dossier `classeur-pc` sur votre ordinateur, sélectionnez **tout son contenu** (les fichiers et les dossiers `www` et `resources`), puis faites-le glisser dans la page GitHub.
3. Attendez la fin du chargement, puis cliquez sur **Commit changes** en bas de la page.

Il est normal que `LISEZMOI.md` et `workflow-android.yml` partent aussi : cela ne gêne pas.

## Étape 3 : vérifier

Sur la page du dépôt, vous devez voir : `www`, `resources`, `package.json`, `package-lock.json`, `capacitor.config.json`, `debug.keystore`.

## Étape 4 : ajouter le fichier de fabrication

Cet envoi doit se faire à la main, car le dossier a un nom spécial.

1. Cliquez sur **Add file**, puis **Create new file**.
2. Dans la case du nom, tapez exactement : `.github/workflows/android.yml`
   (en tapant les `/`, GitHub crée les dossiers tout seul).
3. Ouvrez le fichier `workflow-android.yml` du dossier avec le Bloc-notes, copiez tout son contenu et collez-le dans la grande zone de texte de GitHub.
4. Cliquez sur **Commit changes**, puis encore sur **Commit changes**.

## Étape 5 : attendre la fabrication

1. Cliquez sur l'onglet **Actions** du dépôt.
2. Une ligne « Compiler l'application Android » apparaît avec un point jaune : c'est en cours. Cela prend 5 à 10 minutes.
3. Quand le point devient une coche verte, c'est terminé.

Si une croix rouge apparaît : cliquez sur la ligne, puis sur l'étape marquée en rouge, copiez les dernières lignes du message d'erreur et envoyez-les-moi.

## Étape 6 : installer l'application sur le téléphone

1. Sur le téléphone, ouvrez Chrome, allez sur github.com, connectez-vous, ouvrez le dépôt `classeur-pc`.
2. Sur la page du dépôt, appuyez sur **Releases** (à droite sur ordinateur, plus bas sur téléphone), puis sur **Classeur PC v1**.
3. Dans la liste **Assets**, appuyez sur **ClasseurPC.apk**. Le téléchargement commence.
4. Ouvrez le fichier téléchargé. Android demande d'autoriser l'installation depuis Chrome : acceptez.
5. Si un message de Google Play Protect dit que l'application n'est pas connue, choisissez **Installer quand même**. C'est normal : l'application ne vient pas du Play Store.

L'icône « Classeur PC » (un classeur blanc sur fond vert) apparaît alors parmi vos applications.

## Utilisation

- Choisissez un niveau en haut, ouvrez un thème, puis une leçon.
- Choisissez le type de document (cours, exercices, devoir, correction, barème…) et appuyez sur **Ajouter des fichiers** pour prendre des fichiers dans le dossier de votre téléphone.
- Les fichiers sont copiés dans l'application. Gardez votre dossier d'origine comme sauvegarde.
- Si vous désinstallez l'application ou effacez ses données, les fichiers qu'elle contient disparaissent.

## Mettre l'application à jour plus tard

Quand je vous donne une nouvelle version de `www/index.html` :

1. Dans le dépôt GitHub, ouvrez `www`, puis `index.html`, cliquez sur le crayon (modifier) et remplacez tout le contenu, puis **Commit changes**.
2. GitHub refabrique l'APK tout seul (onglet **Actions**).
3. Téléchargez le nouvel APK dans **Releases** et installez-le par-dessus l'ancien : vos fichiers sont conservés.
