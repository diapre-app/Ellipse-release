# Ellipse — téléchargements

Ce dépôt publie les installeurs officiels d'**Ellipse**, un logiciel de montage vidéo pour Windows : importer ses vidéos, sons et images, les poser sur une timeline, couper, rogner, écouter, et exporter en MP4. L'aperçu montre ce qui sortira, à l'image près.

## Télécharger

**[Dernière version](https://github.com/diapre-app/Ellipse-release/releases/latest)**

| Système | Fichier |
|---------|---------|
| Windows 10 / 11 (64 bits) | installeur `Ellipse-Setup.exe` |

Lien direct vers le dernier installeur : <https://github.com/diapre-app/Ellipse-release/releases/latest/download/Ellipse-Setup.exe>

## Avant d'installer

- **ffmpeg** est indispensable (Ellipse le trouve tout seul) : `winget install Gyan.FFmpeg`
- En option, pour importer une vidéo par son adresse : `yt-dlp` et `gallery-dl`, installés à part.
- En option, pour l'IA (qualité d'image, images/s doublées) : une carte graphique, une NVIDIA de préférence.
- L'installeur n'est pas encore signé : si Windows SmartScreen affiche « Windows a protégé votre ordinateur », clique sur **Informations complémentaires**, puis sur **Exécuter quand même**.

L'installation se fait pour ton compte Windows, sans droits d'administrateur. Tes projets (`Documents\Ellipse`) et tes réglages (`%APPDATA%\Ellipse`) survivent aux mises à jour.

## À propos

Ellipse fait partie de **[Diapre](https://diapre.app/)**, une suite d'apps de bureau faites main (sa page : <https://diapre.app/ellipse/>). Les installeurs sont construits sur le PC de l'auteur puis publiés ici sous un nom fixe : le lien « dernière version » ci-dessus pointe toujours vers la plus récente.
