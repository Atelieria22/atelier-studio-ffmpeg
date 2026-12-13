# FFmpeg LGPL pour Atelier Studio

Ce dépôt héberge la copie de FFmpeg qu'utilise **Atelier Studio** pour lire et encoder la vidéo. Il ne contient pas Atelier Studio.

## Le programme
`ffmpeg-n9.0.2-win64-lgpl-atelier.zip` (Windows 64 bits) contient `ffmpeg.exe`, `ffprobe.exe` et `LICENSE.txt`.

- Version : FFmpeg `n9.0.2-49-gc179411bbb`, compilée le 11 novembre 2026 par le projet FFmpeg-Builds (variante « lgpl », build `autobuild-2026-11-11-12-39`).
- **Non modifié** : les deux programmes sont repris tels quels de la compilation officielle, sans aucun changement.
- Licence : **GNU LGPL version 3 ou ultérieure** (option `--enable-version3`). Aucune option `--enable-gpl` ni `--enable-nonfree`.
- FFmpeg est une marque du projet FFmpeg (https://ffmpeg.org). Ce dépôt n'est pas affilié au projet FFmpeg.

## Le code source correspondant
Tout se trouve dans la même publication (Release) que le programme :

| Fichier | Contenu |
|---|---|
| `FFmpeg-source-n9.0.2-49-gc179411bbb.tar.gz` | Le code source complet de FFmpeg, au commit exact `c179411bbb2864cc71323d3055acda25d5c2aace` |
| `FFmpeg-Builds-scripts-autobuild-2026-11-11-12-39.tar.gz` | Les scripts qui ont servi à la compilation : options de configuration et, pour chaque bibliothèque incluse, son dépôt et sa révision exacte (dossier `scripts.d`) |
| `SHA256SUMS.txt` | Les empreintes des fichiers, pour vérifier qu'ils sont intacts |

Les bibliothèques intégrées au programme (libmp3lame, libopus, libvpx, dav1d, libass…) sont chacune sous leur propre licence libre. Leurs sources exactes sont indiquées dans `scripts.d`. **Si tu souhaites recevoir une copie complète de ces sources**, ouvre une demande dans l'onglet « Issues » de ce dépôt : elle te sera fournie sans frais autres que ceux de la transmission, pendant au moins trois ans après la dernière publication de ce programme.

## Recompiler
Les scripts FFmpeg-Builds permettent de recompiler ce programme à l'identique, ou avec une version modifiée de FFmpeg (voir leur propre README). Atelier Studio appelle FFmpeg comme un programme séparé : tu peux le remplacer par ta propre compilation.

## Licences
- Texte de la licence : `LICENSE.txt` dans le ZIP, et https://www.gnu.org/licenses/lgpl-3.0.html
- FFmpeg : https://ffmpeg.org/legal.html
