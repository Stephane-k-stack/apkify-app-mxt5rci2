# Mon Application

Application Android générée depuis https://nindo-wisdom-path.base44.appm/.

- Nom : Mon Application
- Identifiant : httpsnindowisdompath.base44.app
- Icône : globe
- Couleur principale : #EA580C

## Compiler l'APK avec GitHub (aucune installation)

1. Créez un dépôt **public** sur GitHub et envoyez-y tout le contenu de ce dossier, y compris le dossier caché `.github`.
2. La compilation démarre toute seule (onglet **Actions**, workflow **Build APK**).
3. Après 2 à 4 minutes, l'APK est publié dans l'onglet **Releases** : c'est un vrai fichier `.apk`, prêt à installer, sans rien décompresser.
4. Collez le lien du dépôt dans APKify pour suivre la compilation et télécharger l'APK directement.

## Compiler avec Android Studio

1. Ouvrez ce dossier dans Android Studio (JDK 17, Gradle 8.7).
2. Menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Signature

L'APK produit est signé avec la clé de debug : il s'installe manuellement sur un téléphone, mais Google Play refuse un APK de debug. Pour publier, créez un keystore et signez une version release.
