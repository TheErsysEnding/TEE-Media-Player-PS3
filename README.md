# TEE Media Player PS3

A media player for the PlayStation 3 on TEE's own decoders: H.264, VP9, HEVC (H.265) and MPEG-4 (XviD, DivX) are decoded on the
SPEs of the Cell by **[TEE Decoder PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3)** - up to **4K at 60 pictures a second** -,
sound and photos on the PPU, and the RSX draws a calm, modern 10-foot interface with a sound for every action. Videos, music and
pictures come from the hard disk, from USB sticks and from media servers in your home network. Homebrew for PS3HEN, CFW and DEX -
one package for all.

TEE Media Player PS3 is not affiliated with Sony Interactive Entertainment. It plays your own files; nothing is
copy-protected, and nothing of that kind is worked around.

**Status: V0.3** (26 December 2026), tested on TEE's console with CFW at the stock clock (GPU 500 / VRAM 650 MHz), the longest film 2 hours
5 minutes in one go. V0.3 has not been tried on a console with PS3HEN yet; tell us how it goes. See [CHANGELOG.md](CHANGELOG.md).

**Source code:** the player is developed together with its decoders in
[TEE-Decoder-PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3), folder
[`player/`](https://github.com/TheErsysEnding/TEE-Decoder-PS3/tree/player-0.3/player) (tag `player-0.3`). This page
carries the package, the screenshots and the changelog.

More from TEE: [linktr.ee/theersysending](https://linktr.ee/theersysending)

<p>
<img src="screenshots/home.png" width="49%" alt="Home screen: gallery, USB, hard disk, network, settings">
<img src="screenshots/gallery.png" width="49%" alt="Gallery: videos with a frame of each and their formats">
<img src="screenshots/search.png" width="49%" alt="The search: videos, music and pictures found while you type">
<img src="screenshots/music.png" width="49%" alt="Music player with cover and visualizer">
<img src="screenshots/subtitles.png" width="49%" alt="A video with Arabic subtitles, right to left">
<img src="screenshots/formats.png" width="49%" alt="The page that says which formats play, up to which resolution and bit rate">
<img src="screenshots/viewer.png" width="49%" alt="Picture viewer with the date it was taken, camera and exposure">
<img src="screenshots/network.png" width="49%" alt="Network: the folders of a DLNA media server">
</p>

*Screenshots from the player's simulator (the same renderer arithmetic as on the console), English UI.*

---

## What it does

- **Videos** in MP4 / MOV, MKV / WebM, AVI, TS / M2TS, IVF and as raw H.264 or HEVC:
  - **H.264** up to 4K60 (High, Main and Baseline, 8 bits, whole pictures - also when the file only calls itself interlaced),
  - **HEVC** up to 4K60 with 8 and 10 bits (Main, Main 10), also as phones, drones and cameras record it,
  - **VP9** up to 4K60 (profile 0, YouTube's),
  - **XviD and DivX** (MPEG-4 Part 2) up to 1080p60.
- **HDR films** (HDR10, HLG, Dolby Vision with an HDR10 picture) in right colours on an ordinary television.
- **Sound**: AAC, MP3, AC-3 and E-AC-3 (up to 5.1, mixed to stereo), Apple Lossless (ALAC), Opus, FLAC, Vorbis and PCM. The sound is the
  clock; picture and sound stay within 10 ms. A film whose picture format the player does not know (AV1, for example) plays its sound and says why the picture
  is missing.
- **Subtitles**: SRT, ASS / SSA and WebVTT from the file or beside it (`Film.srt`, `Film.ar.srt` ...), also Arabic and Hebrew
  from right to left; and the picture subtitles of Blu-rays and DVDs (PGS and VobSub), from MKV, MP4, TS and M2TS or beside the film
  (`.sup`, `.idx` with `.sub`).
- **Quick jumps**: in 4K the picture is there 0.13 to 0.25 seconds after the button.
- **The gallery**: put files into `/dev_hdd0/TEE_mediaplayer/` and they appear by themselves - tabs *Videos*, *Music*,
  *Pictures* and *YouTube*, folders up to eight levels deep or everything as one list, every file with its format or the
  reason it does not play. Thumbnails of photos, covers of songs and a frame of every video are made in the background and are
  there at once after the next start. What the PS3's own menu holds (music, photos, videos) is a folder of its own.
- **The search** (Triangle): videos, music, pictures and YouTube at once, while you type, with the letters of your language.
- **USB sticks**: a stick is searched with all its folders and shows up in the gallery; films play straight from it, and Square
  copies a file or a folder into the gallery.
- **Home network (DLNA)**: the card *Network* finds media servers (NAS, router, PC with Jellyfin, Plex, miniDLNA ...) and
  plays their videos, songs and pictures without copying them.
- **YouTube downloads** of [TEE Vanced PS3](https://github.com/TheErsysEnding/TEE-Vanced-PS3) in a tab of their own.
- **Music player**: MP3, FLAC, Apple Lossless, Ogg Vorbis, Opus, AAC (M4A, ADTS), AC-3 and WAV with title, artist, album, year and cover; a folder is
  the queue; shuffle and repeat; the next song starts in 0.1 s; an equalizer and a visualizer. The music keeps playing while you browse.
- **Picture viewer**: JPEG (an own decoder; progressive too, EXIF rotation honoured), HEIC as iPhones take their photos (own decoder on the
  SPEs, up to 48 megapixels, also in HDR), PNG, BMP and GIF (its first picture) up to 8000 x 8000 pixels; zoom down to the picture's own pixels, date taken, camera and exposure, a slideshow with music.
- **Next video by itself** after five seconds (can be turned off), previous / next with L1 / R1.
- **Controller, Blu-ray remote and USB keyboard** at the same time: every button of the remote does what is printed on it, the hints on the
  screen follow the device used last. (The keyboard has not been tried with a real one yet.)
- **Eight languages**: Deutsch, English, Türkçe, Español, Italiano, Русский, Français, Português.

## Installing

1. Download `TEE-Media-Player-PS3-V0.3.pkg` from the
   [releases](https://github.com/TheErsysEnding/TEE-Media-Player-PS3/releases) - one package for PS3HEN, CFW and DEX.
2. Copy it to a USB stick (FAT32) or by FTP to `/dev_hdd0/packages/`, then install it from the XMB with
   *Package Manager > Install Package Files*.
3. **TEE Media Player PS3 V0.3** appears under *TV/Video Services* (title ID `TEEM00001`). It replaces an older version
   (also one installed from the old HEN package); the settings stay.

The first start asks for your language and shows a page with the formats that play. After that the app makes the thumbnails of
the whole library by itself: about two minutes for 7000 files.

## Filling the gallery

```
/dev_hdd0/TEE_mediaplayer/
  video/    videos      (subfolders up to eight levels deep)
  audio/    music       (one folder per album makes a queue)
  bilder/   pictures
```

Copy files there by FTP (for example with webMAN MOD), with a file manager on the console, or from a USB stick inside the app
(Square). The app makes missing folders itself and finds new files within seconds - no restart needed. While a video plays it
does not look, so the hard disk belongs to the video. Files larger than 4 GB do not fit on a FAT32 stick: use FTP or a media server.

## Controls

| Button | Menus | Playing a video | Gallery | Music player | Picture viewer |
|---|---|---|---|---|---|
| X (or Circle) | select, open | pause / play | open | pause / play | zoom in |
| Circle (or X) | back | stop, back | folder up, back | back (music keeps playing) | back to the gallery |
| Left / Right | move | seek 10 s | move | seek 10 s | previous / next picture |
| Up / Down | move in lists | show the bar | move; up from the first row: the tabs | - | pan (zoomed); slideshow: seconds a picture |
| L1 / R1 | page | previous / next video | switch tabs | previous / next track | zoom out / in |
| L2 / R2 | - | seek 60 s | page | - | - |
| Triangle | all files / media only (file browser) | next subtitles, off | search | shuffle | info panel |
| Square | copy into the gallery (USB stick) | - | with / without folders | repeat (off / all / one) | - |
| R3 | - | statistics on / off | - | visualizer on / off | - |
| START | music pause / play (file browser) | pause / play | music pause / play; without music in *Pictures*: slideshow | pause / play | slideshow |
| SELECT | open the music player (file browser) | - | open the music player | - | open the music player |

In the search: the D-pad and X type, Square deletes, Triangle is the space, SELECT changes the letters, L1 / R1 the tab, START goes to
what was found, Circle back.

Which button confirms is the console's own setting; the hints follow it. The Blu-ray remote needs no setting: PLAY, PAUSE, STOP,
previous / next, fast forward / reverse, SLOW / STEP, SUBTITLE, AUDIO, DISPLAY, TIME, TOP MENU, POP UP / MENU, the coloured
buttons (the gallery's tabs) and the digits (a tenth of the film each: 5 is the middle).

## Performance (on the console)

TEE's console, December 2026, stock clock, the decoders on the SPEs alone; the interface keeps running at 59.9 pictures a second
meanwhile. The PS3 shows 1920 x 1080 at most, so a 4K film is seen at half its width and height.

**The heaviest films tried that played without a single lost picture**, in Mbit/s:

| Film | 1080p60 | 1440p60 | 4K30 | 4K60 |
|---|---|---|---|---|
| H.264 | 124 | 129 | 137 | 130 |
| HEVC, 8 bits | 130 | 136 | 139 | 119 |
| HEVC, 10 bits | 131 | 126 | 113 | 141 |
| VP9 (YouTube sends about 20 to 30 in 4K) | 118 | 107 | 78 | 74 |

Nearly all of these numbers are the heaviest film that was tried, not the limit. Above about 145 Mbit/s the network was too slow for the test, not the decoder; a VP9 film of 99 Mbit/s in 4K60
lost 1 of 600 pictures. In the two heaviest VP9 films a few pictures (3 of 300 and 33 of 600) were made without their edge filter to keep the time.

| Other films | Result |
|---|---|
| Copies of UHD Blu-rays (HEVC 4K24, 10 bits, HDR10) up to 90 Mbit/s | no picture lost |
| The same with heavy film grain, 76 and 106 Mbit/s | none |
| XviD / DivX in SD up to 1080p60 | no picture lost |
| H.264 in 4K60 whose encoder does not say how its pictures are ordered (rare), 60 Mbit/s | none (the test build before: 15 of 611) |
| Films with picture subtitles of Blu-rays and DVDs, up to 4K60 | none; a subtitle is on the screen within 20 ms of its time, in the heaviest 4K films within 110 |

Phone films here are made with the same kind of encoder; a film of a real iPhone has not been tried. When a film is too heavy, the decoder first
leaves out the edge filter of single pictures, then makes pictures in 1920 x 1080 - all a television gets from a PS3 anyway -, and
the sound stays in step.

| Pictures, music, library | Result |
|---|---|
| 12-megapixel photo (JPEG 4000 x 3000) on the full screen | 0.45 - 0.7 s |
| JPEG 8000 x 8000 (64 MP) | 1.1 - 1.5 s |
| HEIC photo with 12 / 48 megapixels | 0.5 / 1.6 s |
| A folder of such photos without thumbnails yet | the first 15 after 0.4 s |
| Next song | title at once, cover after 0.02 s, sound after 0.1 s |
| First look at a library of 6900 files | 6 s; from the second start on it is there at once |

## Limits of V0.3

- Not yet: AV1, MPEG-1/2 (DVDs, many TV recordings), WMV / VC-1, VP9 with 10 bits (profile 2), subtitles of TV recordings (DVB, teletext),
  media servers that need https or a password.
- H.264: no interlaced films (1080i), no 10 bits. VP9: no films with segments (some screen recorders and browsers, ffmpeg with `-aq-mode`), 4K only
  with tile columns (YouTube's has them). HEVC: no 4:2:2 or 4:4:4, no tiles. Dolby Vision without an HDR10 picture (profile 5)
  does not play. The app names the reason in its list.
- Sound: no DTS, TrueHD or WMA yet - the picture then plays without sound (with a note).
- Picture subtitles were tried with made ones and with what ffmpeg writes: a real disc's have not been here yet.
- A UHD disc's own `.m2ts` file (not a copy in MKV) above about 60 Mbit/s may stop and go on again and again: in such a file the sound lies up to a second behind its pictures. The version after this one
  cures that.
- HDR is brought to the brightness and the colours of an ordinary television; the PS3 sends no HDR signal.
- Slow motion of phones (1080p with 120 or 240 pictures a second) plays at its right speed; the television shows 60 of them a second.
- One video at a time; a video stops the music (the queue stays).
- Audio CDs are built in, but switched off (*Settings > Audio CDs*) until they have been tested with a disc in a real drive.
- Pictures: at most 65 million pixels (8000 x 8000, or a phone's "64 MP") and 120 MB of working memory while decoding - roughly
  JPEG up to 64 MP, PNG 20 MP (with transparency 15 MP). A picture that is too large names the largest size of its kind.
  Animated GIFs show their first picture.
- The gallery reads eight folder levels, up to 32768 files and 4096 folders of each kind.

## Building

From [TEE-Decoder-PS3](https://github.com/TheErsysEnding/TEE-Decoder-PS3) with the PSL1GHT toolchain in `~/ps3dev`
(GCC 13):

```bash
git clone https://github.com/TheErsysEnding/TEE-Decoder-PS3.git
cd TEE-Decoder-PS3
sh player/third_party/build_libs.sh ppu
make -C player/ps3 -j8
```

The package lands in `player/ps3/build/` (`tee-media-player.pkg`). `build_libs.sh` builds libopus, FAAD2, minimp3, dr_flac,
stb_vorbis and stb_image from a source cache and checks their checksums first (`player/third_party/ORIGIN.md`). The player's
tests and the console runs: `player/docs/TESTING.md`; the German README: `player/README.md`.

## Licence

**GPL-3.0** (see [LICENSE](LICENSE)), as its source in TEE-Decoder-PS3. Copyright (C) 2026 TEE (GitHub:
TheErsysEnding). Written with AI assistance (Claude).

Inside: the fonts Lato and Source Code Pro (SIL Open Font License 1.1), Noto Sans Arabic and Noto Sans Hebrew (SIL Open Font
License 1.1), Roboto's Cyrillic letters (Apache License 2.0), libopus (BSD-3-Clause), FAAD2 (GPL-2.0-or-later - *Code from
FAAD2 is copyright (c) Nero AG, www.nero.com*), minimp3 (CC0), dr_flac (public domain or MIT-0), stb_vorbis and stb_image
(public domain or MIT). The H.264 decoder is under the LGPL-2.1-or-later. Details:
[`player/docs/CREDITS.md`](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/CREDITS.md).

VP9 comes with Google's royalty-free patent grant; H.264, HEVC and MPEG-4 are or were covered by patents held by many companies. This
project is non-commercial; whoever distributes it is responsible for what their country requires. This note is not legal
advice.
