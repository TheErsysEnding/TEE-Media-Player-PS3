# TEE Media Player PS3

A media player for the PlayStation 3 on TEE's own decoders: VP9 and HEVC (H.265) are decoded on the SPEs of the Cell
by **[TEE Decoder PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3)**, the sound on the PPU, and the RSX draws a
calm, modern 10-foot interface with a sound for every action. Since V0.0.2 it has a **gallery like a phone's**:
videos, music and pictures from one folder on the hard disk, watched live, with a music player and a picture viewer.
Homebrew for CFW and PS3HEN.

TEE Media Player PS3 is not affiliated with Sony Interactive Entertainment. It plays your own files; nothing is
copy-protected, and nothing of that kind is worked around.

**Status: V0.0.2** (3 December 2026), tested on TEE's console at the stock clock (GPU 500 / VRAM 650 MHz). See
[CHANGELOG.md](CHANGELOG.md).

**Source code:** the player is developed together with its decoders in
[TEE-Decoder-PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3), folder
[`player/`](https://github.com/TheErsysEnding/TEE-Decoder-PS3/tree/player-0.0.2/player) (tag `player-0.0.2`). This
page carries the packages, the screenshots and the changelog.

More from TEE: [linktr.ee/theersysending](https://linktr.ee/theersysending)

<p>
<img src="screenshots/home.png" width="49%" alt="Home screen with the gallery card">
<img src="screenshots/gallery.png" width="49%" alt="Gallery: videos with their formats">
<img src="screenshots/music.png" width="49%" alt="Music player">
<img src="screenshots/viewer.png" width="49%" alt="Picture viewer with the mini player">
</p>

*Screenshots from the player's simulator (the same renderer arithmetic as on the console), English UI.*

---

## What it does

- **Videos** in WebM / Matroska, MP4 / MOV, IVF and raw HEVC: **VP9** (profile 0) and **HEVC Main** up to 4K, with
  Opus, AAC, MP3, FLAC or Vorbis sound. 1080p60, 1440p60 and 4K30 play in real time (see Performance), the sound is
  the clock, pictures and sound stay within 10 ms.
- **The gallery**: put files into `/dev_hdd0/TEE_mediaplayer/` and they appear by themselves - tabs *Videos*,
  *Music* and *Pictures* with their counts, folders up to four levels deep, every file with its format, codec,
  resolution or length, or the reason it does not play. New files carry a *NEW* badge, the home screen says
  "2 new videos".
- **Music player**: MP3, FLAC, Ogg Vorbis, Opus, AAC (M4A, ADTS) and WAV; title, artist and album from the tags. A
  folder is the queue; shuffle and repeat; gapless ends trimmed. The music keeps playing while you browse (mini player
  at the bottom).
- **Picture viewer**: JPEG (progressive too, EXIF rotation honoured), PNG, BMP and GIF (its first picture) up to
  8000 x 8000 pixels; zoom down to the picture's own pixels, pan, an info panel and a slideshow (with music). A
  picture that is too large says so and names the largest size it could show:

  <img src="screenshots/picture-too-large.png" width="49%" alt="A picture too large names its largest size">
- **Statistics** while playing (Triangle): decoder, pictures a second, dropped pictures, A/V offset, sound.
- **German and English**, the console's own confirm button (X or Circle), sounds that can be turned off.

## Installing

1. Download from the [releases](https://github.com/TheErsysEnding/TEE-Media-Player-PS3/releases):
   - **CFW:** `TEE-Media-Player-PS3-V0.0.2.pkg`
   - **PS3HEN:** `TEE-Media-Player-PS3-V0.0.2-HEN.pkg`
2. Copy it to a USB stick (FAT32) or by FTP to `/dev_hdd0/packages/`, then install it from the XMB with
   *Package Manager > Install Package Files*.
3. **TEE Media Player PS3 V0.0.2** appears under *Game* (title ID `TEEM00001`). Installed over V0.0.1, it replaces
   it; the settings stay.

## Filling the gallery

```
/dev_hdd0/TEE_mediaplayer/
  video/    videos      (subfolders up to four levels deep)
  audio/    music       (one folder per album makes a queue)
  bilder/   pictures
```

Copy files there by FTP (for example with webMAN MOD) or with a file manager on the console. The app makes missing
folders itself and looks for new files every 1.5 seconds - no restart needed. While a video plays it does not look,
so the hard disk belongs to the video.

## Controls

| Button | Menus | Playing a video | Gallery | Music player | Picture viewer |
|---|---|---|---|---|---|
| X (or Circle) | select, open | pause / play | open | pause / play | zoom in |
| Circle (or X) | back | stop, back | folder up, back | back (music keeps playing) | back to the gallery |
| Left / Right | move | seek 10 s | move | seek 10 s | previous / next picture |
| Up / Down | move in lists | show the bar | move | - | pan (zoomed) |
| L1 / R1 | page | seek 60 s | switch tabs | previous / next track | zoom out / in |
| Triangle | - | statistics on / off | - | shuffle | info panel |
| Square | - | - | - | repeat (off / all / one) | - |
| START | - | pause / play | music pause / play | pause / play | slideshow |
| SELECT | - | - | open the music player | - | open the music player |

Which button confirms is the console's own setting; the hints follow it. The left stick pans in the picture viewer.

## Performance (V0.0.2, on the console)

TEE's console, 3 December 2026, stock clock, the decoders on the SPEs alone; the interface keeps running at 59.9
frames a second meanwhile.

| Video | Result |
|---|---|
| VP9 1080p60 (12 Mbit/s) | real time, 1 picture dropped |
| VP9 1440p60 (YouTube, 13 / 23 Mbit/s) | real time; 0 and 3 of 2736 pictures dropped (V0.0.1: 33) |
| VP9 4K30 (YouTube, 18 / 22 Mbit/s) | real time, none dropped |
| HEVC 1080p60 (8 / 20 Mbit/s) | real time, 0 / 1 dropped |
| HEVC 1440p60 (15 / 35 Mbit/s) | real time, none dropped |
| HEVC 4K30 (20 Mbit/s) | real time; 0, and 5 - 9 in one heavy scene |
| VP9 4K30 32 Mbit/s, HEVC 4K30 50 Mbit/s | not yet in real time (24 / 26 pictures a second) |

| Pictures and music | Result |
|---|---|
| 12-megapixel photo (JPEG 4000 x 3000) | sharp after 2.0 - 2.2 s |
| JPEG 8000 x 8000 (64 MP) | 6.3 - 6.9 s |
| Slideshow with music | no gap in the music |
| Music | every format to its end without a gap (50 of 50 test tracks) |
| Gallery | files copied by FTP appear after at most 1.3 s |

## Limits of V0.0.2

- Not yet: H.264 (the [TEE Decoder](https://github.com/TheErsysEnding/TEE-Decoder-PS3/tree/main/h264) is to come into
  the player), AV1, MPEG-1/2, HEVC Main10 / HDR, VP9 profile 2, subtitles, network sources.
- Sound: no AC-3, E-AC-3 or DTS yet - the picture then plays without sound (with a note).
- One video at a time; a video stops the music (the queue stays).
- Pictures: at most 64 megapixels (8000 x 8000) and 120 MB of working memory while decoding - roughly JPEG up to
  64 MP, JPEG 4:4:4 39 MP, progressive JPEG 25 MP, PNG 20 MP (with transparency 15 MP). Pictures are decoded on the
  PPU, so a large photo takes a moment. Animated GIFs show their first picture.
- The gallery reads four folder levels and up to 4096 files of each kind.
- Fragmented MP4 files without an index play only forwards.

## Building

From [TEE-Decoder-PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3) with the PSL1GHT toolchain in `~/ps3dev`
(GCC 13):

```bash
git clone https://github.com/TheErsysEnding/TEE-Decoder-PS3.git
cd TEE-Decoder-PS3
sh player/third_party/build_libs.sh ppu
make -C player/ps3 -j8
```

The packages land in `player/ps3/build/` (`tee-media-player.pkg` for CFW, `tee-media-player.gnpdrm.pkg` for HEN).
`build_libs.sh` builds libopus, FAAD2, minimp3, dr_flac, stb_vorbis and stb_image from a source cache and checks their
checksums first (`player/third_party/ORIGIN.md`). The player's tests and the console runs:
`player/docs/TESTING.md`; the German README: `player/README.md`.

## Licence

**GPL-3.0** (see [LICENSE](LICENSE)), as its source in TEE-Decoder-PS3. Copyright (C) 2026 TEE (GitHub:
TheErsysEnding). Written with AI assistance (Claude).

Inside: the fonts Lato and Source Code Pro (SIL Open Font License 1.1), libopus (BSD-3-Clause), FAAD2
(GPL-2.0-or-later - *Code from FAAD2 is copyright (c) Nero AG, www.nero.com*), minimp3 (CC0), dr_flac (public domain
or MIT-0), stb_vorbis and stb_image (public domain or MIT). Details:
[`player/docs/CREDITS.md`](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/CREDITS.md).

VP9 comes with Google's royalty-free patent grant; HEVC is covered by patents held by many companies. This project
is non-commercial; whoever distributes it is responsible for what their country requires. This note is not legal
advice.
