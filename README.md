# Phantom Video Player Area 512 Cap

Frost dual-screen `.avi` movie player for the M5 Cardputer ADV with the
AREA512 / Term512 top screen. A mod of [wisnc/frost](https://github.com/wisnc/frost).

## v1

Tested on hardware 2026-12-08: both screens play together, background
playback while browsing, instant switch between movies.

- Boot: large neon-orange AREA 512 background, FROST in turquoise,
  "video player" in white.
- UI: left movie list (neon-orange border, turquoise titles), Now Playing
  (turquoise border, orange text), queue (orange border, lines alternate
  orange / turquoise).
- Plays `.avi` (MJPEG 240x135, 20 fps, MP3 audio) from `/Movie` on the SD card.

## Install

- USB: flash `phantom-video-player-area-512-cap-v1.bin` at `0x0`.
- SD / M5 Launcher: install `phantom-video-player-area-512-cap-v1-sd.bin`.
