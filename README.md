# Axis Zipstream by Lutarym

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

Home Assistant integration for Axis cameras. Controls Zipstream and frame rate
through its own stream profile without changing existing camera settings.

## Tested with

- AXIS P3225-LVE Mk II, AXIS OS 9.80.121

Other Axis cameras with VAPIX will probably work but have not been tested.

## What the integration does

- During setup it reads the model, serial number, `Image.I0.MPEG`, all
  stream profiles and all installed ACAP applications from the camera.
  Entities are only created afterwards.
- It creates its own stream profile named `HomeAssistant`.
- It writes parameter changes only to this profile.
- It offers a selection of which stream profile is shown live.

## What the integration does not do

- It does not write any global camera parameters (`Image.I0.MPEG.*`).
- It does not change any other stream profiles.

A recorder running in parallel, such as Synology Surveillance Station,
therefore remains unaffected.

## Installation

1. Copy the folder `custom_components/axis_zipstream` to
   `<config>/custom_components/`.
2. Restart Home Assistant.
3. Settings, Devices & services, Add integration, "Axis Zipstream by Lutarym".

## Configuration

During setup: host, user name, password, optionally the port.

Can be changed later with "Configure" on the integration entry:
resolution, frame rate, compression, Zipstream strength, FPS mode, GOP mode.

The list for the Zipstream strength is read from the camera at runtime
(`param.cgi?action=listdefinitions`). If the camera reports nothing, a
fallback list is used.

The interface is available in German, English, French and Japanese.

## Entities

Home Assistant forms the entity names from the language set there. The table shows the English names.

| Entity | Type | Meaning |
| --- | --- | --- |
| `camera.<device>` | Camera | Live image of the selected profile |
| `select.<device>_stream_profile` | Select | Selection of the profile for the live image |
| `sensor.<device>_<app>` | Sensor | Status of an installed ACAP application |
| `select.<device>_resolution` | Select | Resolution, list read from the camera |
| `select.<device>_video_codec` | Select | Codec, derived from `Properties.Image.Format` |
| `select.<device>_zipstream_strength` | Select | Zipstream strength |
| `select.<device>_zipstream_fps_mode` | Select | `fixed` or `dynamic` |
| `select.<device>_zipstream_gop_mode` | Select | `fixed` or `dynamic` |
| `number.<device>_frame_rate` | Number | Frame rate 1 to 30 |
| `number.<device>_compression` | Number | Compression level 0 to 100 |

Zipstream is an H.264 technology. As soon as another codec is selected, the
three Zipstream entities are marked as unavailable and the `videoz*`
arguments are not written to the profile.

All setting entities write only to the stream profile `HomeAssistant`. The
list of resolutions comes from `Properties.Image.Resolution`, the list of
Zipstream strengths from `param.cgi?action=listdefinitions`.

A diagnostic sensor is created for each installed ACAP application. Its state
is the status reported by the camera, for example `Running`. The vendor,
version, ApplicationID, licence status and the URL of the configuration page
are available as attributes.

The query only runs if the camera reports
`Properties.EmbeddedDevelopment.Version` 1.20 or later.

## Choosing the transport

Two entities determine how the live image is delivered.

**Transport** (`select`)

| Value | Path | Codec | Zipstream | Stream profile |
| --- | --- | --- | --- | --- |
| `rtsp` | `/axis-media/media.amp` | selectable | yes, with H.264 | yes |
| `http` | `/axis-cgi/mjpg/video.cgi` | always Motion JPEG | no | no |

**Video codec** (`select`)

Only usable with `rtsp`, otherwise marked as unavailable. The values come from
`Properties.Image.Format`. Zipstream only works with `h264`, so the three
Zipstream entities are also unavailable with any other codec.

The HTTP path has no stream profile. Resolution, frame rate and compression
are appended directly to the address there.

## Behaviour with several cameras

- One HTTP session is opened and reused per camera, not one per request.
- Simultaneous requests to the same camera are limited to 2.
- The capabilities of the camera (resolutions, formats, Zipstream values) are
  read once, not on every update.
- Still images are not cached.
- The preview uses the continuous MJPEG stream of the camera
  (`/axis-cgi/mjpg/video.cgi`), not repeated single image requests.
- Each camera has its own session, its own throttle and its own coordinator.
  Several cameras are queried at the same time, not one after another.

## Notes

- `videozgopmode=dynamic` can create long keyframe intervals. Some players
  handle this badly. The default is therefore `fixed`.
- `videozfpsmode=dynamic` lowers the frame rate when there is little motion.
  In some clients the stream can look frozen as a result.
- Digest authentication requires aiohttp 3.12 or later.

## License

GNU General Public License v3.0 (GPL-3.0), see LICENSE.
