# By The Fire — fichiers d'installation

Ce dépôt ne contient que les versions publiées de **By The Fire TV** (lecteur IPTV pour Windows, Android et Android TV) et de **By The Fire Tracker**. Le code source est privé.

Lecteur uniquement : aucun contenu n'est fourni.

## Télécharger

Dans les [releases](https://github.com/vr0umvr0um/by-the-fire-releases/releases) :

- `ByTheFireTV-<version>-windows-setup.exe` : installateur Windows.
- `ByTheFireTV-<version>-windows-portable.zip` : version Windows sans installation.
- `ByTheFireTV-<version>-android-arm64-v8a.apk` : téléphones et TV récents.
- `ByTheFireTV-<version>-android-armeabi-v7a.apk` : box TV et appareils plus anciens.
- `SHA256SUMS.txt` : empreintes des fichiers. Sous Windows, comparer avec `Get-FileHash <fichier>`.

## Mises à jour

By The Fire TV cherche ici une nouvelle version au démarrage (et dans Réglages), vérifie son empreinte SHA-256 puis l'installe par-dessus : sources et réglages sont conservés.
