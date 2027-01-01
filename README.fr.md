# Axis Zipstream by Lutarym

[English](README.md) · [Deutsch](README.de.md) · **Français** · [日本語](README.ja.md)

Intégration Home Assistant pour caméras Axis. Elle pilote Zipstream et la
fréquence d’images par son propre profil de flux, sans modifier les réglages
existants de la caméra.

## Testée avec

- AXIS P3225-LVE Mk II, AXIS OS 9.80.121

D’autres caméras Axis avec VAPIX fonctionnent probablement, mais n’ont pas été
testées.

## Ce que fait l’intégration

- Lors de la configuration, elle lit dans la caméra le modèle, le numéro de
  série, `Image.I0.MPEG`, tous les profils de flux et toutes les applications
  ACAP installées. Les entités ne sont créées qu’ensuite.
- Elle crée son propre profil de flux nommé `HomeAssistant`.
- Elle écrit les modifications de paramètres uniquement dans ce profil.
- Elle permet de choisir le profil de flux affiché en direct.

## Ce que l’intégration ne fait pas

- Elle n’écrit aucun paramètre global de la caméra (`Image.I0.MPEG.*`).
- Elle ne modifie aucun autre profil de flux.

Un enregistreur fonctionnant en parallèle, par exemple Synology Surveillance
Station, n’est donc pas affecté.

## Installation

1. Copier le dossier `custom_components/axis_zipstream` dans
   `<config>/custom_components/`.
2. Redémarrer Home Assistant.
3. Paramètres, Appareils et services, Ajouter une intégration, « Axis Zipstream by Lutarym ».

## Configuration

Lors de la configuration : hôte, nom d’utilisateur, mot de passe, port en option.

Modifiable ensuite avec « Configurer » sur l’entrée de l’intégration :
résolution, fréquence d’images, compression, intensité Zipstream, mode FPS, mode GOP.

La liste des intensités Zipstream est lue dans la caméra pendant l’exécution
(`param.cgi?action=listdefinitions`). Si la caméra ne renvoie rien, une liste
de remplacement est utilisée.

L’interface est disponible en allemand, anglais, français et japonais.

## Entités

Home Assistant forme les noms d’entités à partir de la langue qui y est réglée. Le tableau indique les noms anglais.

| Entité | Type | Signification |
| --- | --- | --- |
| `camera.<device>` | Camera | Image en direct du profil sélectionné |
| `select.<device>_stream_profile` | Select | Choix du profil pour l’image en direct |
| `sensor.<device>_<app>` | Sensor | État d’une application ACAP installée |
| `select.<device>_resolution` | Select | Résolution, liste lue dans la caméra |
| `select.<device>_video_codec` | Select | Codec, déduit de `Properties.Image.Format` |
| `select.<device>_zipstream_strength` | Select | Intensité Zipstream |
| `select.<device>_zipstream_fps_mode` | Select | `fixed` ou `dynamic` |
| `select.<device>_zipstream_gop_mode` | Select | `fixed` ou `dynamic` |
| `number.<device>_frame_rate` | Number | Fréquence d’images de 1 à 30 |
| `number.<device>_compression` | Number | Taux de compression de 0 à 100 |

Zipstream est une technique H.264. Dès qu’un autre codec est choisi, les trois
entités Zipstream sont marquées comme indisponibles et les arguments `videoz*`
ne sont pas écrits dans le profil.

Toutes les entités de réglage écrivent uniquement dans le profil de flux
`HomeAssistant`. La liste des résolutions provient de
`Properties.Image.Resolution`, celle des intensités Zipstream de
`param.cgi?action=listdefinitions`.

Un capteur de diagnostic est créé pour chaque application ACAP installée. Son
état est celui signalé par la caméra, par exemple `Running`. Les attributs
indiquent le fabricant, la version, l’ApplicationID, l’état de la licence et
l’URL de la page de configuration.

La requête n’est exécutée que si la caméra signale
`Properties.EmbeddedDevelopment.Version` 1.20 ou plus récent.

## Choisir la transmission

Deux entités déterminent la façon dont l’image en direct est fournie.

**Transmission** (`select`)

| Valeur | Chemin | Codec | Zipstream | Profil de flux |
| --- | --- | --- | --- | --- |
| `rtsp` | `/axis-media/media.amp` | au choix | oui, avec H.264 | oui |
| `http` | `/axis-cgi/mjpg/video.cgi` | toujours Motion JPEG | non | non |

**Codec vidéo** (`select`)

Utilisable uniquement avec `rtsp`, sinon marqué comme indisponible. Les valeurs
proviennent de `Properties.Image.Format`. Zipstream n’agit qu’avec `h264` ; avec
un autre codec, les trois entités Zipstream sont donc aussi indisponibles.

Le chemin HTTP ne connaît pas de profil de flux. La résolution, la fréquence
d’images et la compression y sont ajoutées directement à l’adresse.

## Comportement avec plusieurs caméras

- Une session HTTP est ouverte et réutilisée par caméra, et non une par requête.
- Les requêtes simultanées vers une même caméra sont limitées à 2.
- Les capacités de la caméra (résolutions, formats, valeurs Zipstream) sont lues
  une seule fois, et non à chaque mise à jour.
- Les images fixes ne sont pas mises en cache.
- L’aperçu utilise le flux MJPEG continu de la caméra
  (`/axis-cgi/mjpg/video.cgi`), et non des requêtes répétées d’images fixes.
- Chaque caméra a sa propre session, sa propre limitation et son propre coordinator.
  Plusieurs caméras sont interrogées en même temps, et non l’une après l’autre.

## Remarques

- `videozgopmode=dynamic` peut créer de longs intervalles entre images clés.
  Certains lecteurs le supportent mal. La valeur par défaut est donc `fixed`.
- `videozfpsmode=dynamic` réduit la fréquence d’images quand il y a peu de
  mouvement. Dans certains clients, le flux peut alors sembler figé.
- L’authentification Digest nécessite aiohttp 3.12 ou plus récent.

## Licence

GNU General Public License v3.0 (GPL-3.0), voir LICENSE.
