# Préparation de l'environnement
## Requis technique
Pour installer cet application, voici les requis pour Windows:
CPU avec 4 Coeurs.
8Gb de mémoire vive
20Gb d'espace disponible
Avoir activé VM acceleration
### Ajout des clés SHA de votre machine pour l'authentification.
Si vous désirez lancer l'application à partir de votre ordinateur, vous devez donner les clés SHA1 à l'administrateur de Firebase. Sinon vous le pourrez pas vous authentifier rendu sur l'application. Vous devez donc lancer la commande `keytool -list -alias androiddebugkey -keystore %USERPROFILE%\.android\debug.keystore` dans un command prompt et suivre les informations. La clé SHA1 devra être ensuite communiqué a un administrateur du Firebase du projet.
## Installation de Flutter
L'application a été développé pour iOS et Android, mais seulement Android a été testé. Pour rouler l'application sur Android, il faut Android Studio installé sur la machine.
### Installer Android Studio
https://developer.android.com/studio/install#windows
Installer Android Studio et insaller Certains conposants:
Android SDK Platform, API 34.0.0
Android SDK Command-line Tools
Android SDK Build-Tools
Android SDK Platform-Tools
Android Emulatotr
https://developer.android.com/studio/install#windows
### Installer Flutter SDK
dans le Command Palette de Visual Studio, écrire Flutter: New Project. Choisie "Download SDK" si vous n'avez pas déjà installé Flutter sur votre machine.
À l'option Which Flutter template?, faire escape.
Une fenêtre de dialogue Select Folder for Flutter SDK va apparaitre. Sélectionner où vous voulez installer Flutter
Sélectionner "Clone Flutter"
Attendre que l'installation se fasse.
Lorsque l'installation est fini, vous aurez la notification: Do you want to add the Flutter SDK to PATH so it's accessible
in external terminals? Cliquer sur "Add SDK to PATH"
### Configurer le développement d'Android
Dans Android Studio, aller dans les Settings, pour voir le SDK Manager
(Si vous avez un projet d'ouvert, aller dans Tools > Device Manager.
Si vous avez la fenêtre "Welcome to Android Studio" allez dans More Options > Open > Device Manager.)
Cliquer sur Virtual
Cliquer sur Create Device
Sélectionner Téléphone
Cliquer Next
Cliquer sur x86 Images
Sélectionner une image Avec la version 14 d'Android
Cliquer sur l'icone de téléchargement, si présent.
Cliquer sur Next
Aller dans Show Advanced Settings puis dans Emulated Performance
Dans Graphics, sélectionner Hardware - GLES 2.0
Cliquer sur Finish
Dans le dialogue de Deice Manager, cliquer sur Run.
## Accepter la license Android
Lancer un Command Promt, en tant qu'administrateur
Lancer cette commande
`C:> flutter doctor --android-licenses`
puis accepter la license.
## Rouler Flutter doctor.
Rouler la commande `C:> flutter doctor` dans un command prompt. S'assurer qu'il y a aucune erreur, sauf pour Chrome et Visual Studio. S'il y a des erreurs, rouler la commande `C:> flutter doctor -v` et faire les oppérations proposés
# Installer l'application
Cloner le projet dans Github.
Dans Visual Studio Code, lancer Flutter: New project, dans le Command Palette. Choisir le dossier cloné de Github.
Dans le terminal de Visual Studio code, lancer la commande cd `.\passeport_nautique_estrie\`, puis `flutter pub get`, e finalment `Flutter run`. Dans la fenêtre de dialogue Select a device to use, choisir l'émulateur que vous avez configuré précedemment






