# Changelog - TEE Media Player PS3

The source and every test named here: [TEE-Decoder-PS3/player](https://github.com/TheErsysEnding/TEE-Decoder-PS3/tree/main/player).

## V0.3 (26 December 2026)

Everything since V0.0.2. V0.0.3 to V0.2 were test builds and never released; the source's own history
([player/docs/HISTORY.md](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/HISTORY.md)) tells what came with which.

**Video**

- **4K at 60 pictures a second**, in H.264, HEVC and VP9. The decoders (TEE Decoder 1.8.1, TEE HEVC 0.8.0, TEE VP9 0.8.0) are about two to more than
  four times as fast as in V0.0.2: every SPE takes any job and changes its own program for it in 0.03 to 0.13 ms, the programs are new or laid out
  anew, and the pictures lie in memory so that the SPEs do not wait for one memory bank.
- **15 finished 4K pictures wait in the RSX's own memory** and carry a film over its heaviest pictures.
- **When time runs out**, the decoder leaves out the edge filter of single pictures, then makes pictures or a whole group of them in 1920 x 1080, which is all
  the PS3 shows on a television. Hardly a film needs it.
- **In step with the display**: films of exactly 60, 30 or 24 pictures a second no longer lose one every 17 seconds.
- **Played in one go on the PS3**, to the end, without a lost picture or a gap in the sound: 2 hours 5 minutes of H.264 1080p60 (449,625 pictures), 45 minutes of
  HEVC 4K60 with 10 bits at 58 Mbit/s (163,200) and 38 minutes of VP9 1440p60 (137,980). The free memory stayed the same from the first minute to the last.
- **H.264** (new): Baseline, Main and High, CABAC and CAVLC, up to 512 slices a picture, up to 4K60, every width from 128 pixels, also standing on end.
- **MPEG-4** (new): XviD and DivX 4 to 6 on a decoder of our own, up to 1080p60, with quarter pixels, global motion and interlaced pictures.
- **HEVC with 10 bits** (Main 10, new), up to 4K60; **HDR10, HLG and Dolby Vision with an HDR10 picture** in right colours on an ordinary television.
- **Quick jumps**: in 4K the picture is there after 0.13 to 0.25 seconds, before 0.45 to 1.6. The film goes on at the key frame nearest to the place.
- **Films in their right shape**: non-square pixels, phone films that stand upright.
- **A film whose picture cannot be decoded** plays its sound and says why the picture is missing.

**Containers and sound**

- **AVI, TS and M2TS** beside MP4 / MOV and MKV / WebM.
- **AC-3 and E-AC-3** up to 5.1 (mixed to stereo) and **Apple Lossless** (ALAC, up to 192 kHz) on decoders of our own.
- An **equalizer** (bass, middle, treble) for everything one hears, a **visualizer** in the music player, covers and the year of a song, the next song after 0.1 s.
- **Audio CDs** are built in, but switched off until they have been tested with a disc in a real drive.

**Subtitles**

- SRT, ASS / SSA and WebVTT from MKV and MP4 or beside the film, also **Arabic and Hebrew from right to left** (issue #2).
- The **picture subtitles of Blu-rays and DVDs** (PGS and VobSub) from MKV, MP4, TS and M2TS or beside the film; forced ones appear by themselves.
- Some quite ordinary H.264 films ended after their first picture or lost their last ones: the program that wrote them left a few bytes behind every picture. They play now.

**Gallery**

- **Media servers in the home network (DLNA)**: videos, songs and pictures without copying them (issue #2).
- **A search** over videos, music, pictures and YouTube while one types, with the letters of the language.
- **USB sticks** with all their folders in the gallery; films play from the stick, Square copies into the gallery.
- **YouTube downloads of TEE Vanced** and **the media of the PS3's own menu**.
- **Thumbnails of the whole library by themselves**, in the background, kept for the next start; a frame of every video.
- 6900 files are looked through in 6 seconds; up to 32768 files and eight folder levels; everything as one list if one likes.
- **Photos** about four times as fast (an own JPEG decoder), with the date taken, the camera and the exposure.
- **HEIC photos**, as iPhones take them, on the SPEs: 12 megapixels in about half a second, 48 in about a second and a half.

**And**

- **Eight languages**: Deutsch, English, Türkçe, Español, Italiano, Русский, Français, Português; a choice at the first start.
- **A page of the formats** that play, up to which resolution and bit rate.
- **The Blu-ray remote** does what is printed on its buttons; a USB keyboard types into the search (not tried with a real one yet).
- The next video by itself, L1 / R1 previous / next video, L2 / R2 a minute back / on; the statistics are on R3 now.
- **One package** for PS3HEN, CFW and DEX. The app stands under *TV/Video Services* now.

**Tested** on TEE's console with CFW at the stock clock: 739 test points in 58 lists of films, music, pictures and random buttons, with the heaviest films, a
copy of a UHD Blu-ray, two-hour films and files up to 60 GB, none failed. The decoders compared picture by picture with the reference: HEVC 99 streams with 4,040 pictures, VP9 4,472
pictures, H.264 1,333, all equal; and on a Mac 1,160 films that came with macOS, iMovie and other programs. Not tested: a console with PS3HEN, a film of a real iPhone, subtitles of a
real disc, a real USB keyboard.

## V0.0.2 (3 December 2026)

TEE's wishes for the next update (3 Dec, 00:05): keep improving, a smaller statistics panel, and a library watched
live in /dev_hdd0/TEE_mediaplayer - videos, music and pictures listed with their formats, a gallery like a phone's.

- **The media library** (`src/library`, `mp_library.h`): the folders `video/`, `audio/` and `bilder/`, made when
  missing; a low-priority thread looks at them every 1.5 s (an unchanged folder costs one listing), down to 4 levels,
  up to 4096 items a kind; every file gets the demuxer's quick look (pictures: the picture module's look at their
  header) once, again when it changes; "new" until opened (kept in `library.seen`); held while a video plays.
- **The gallery** (`scr_gallery.c`): tabs Videos, Musik, Bilder with their counts, folders, cards and rows with
  formats, codecs, sizes, lengths, the reason a file cannot be played; the home screen's gallery card with live counts
  and a note when files appear (with its own chime).
- **Sound files and the music player** (`scr_music.c`, `ui_music.c`): Ogg (Opus, Vorbis), WAV / RF64 (PCM), ADTS
  AAC, raw MP3 and FLAC, sound-only WebM / Matroska / MP4, their tags; MP3 (minimp3), FLAC (dr_flac) and Vorbis
  (stb_vorbis) decoders besides Opus and AAC; the folder as the queue, shuffle, repeat, gapless ends trimmed; the mini
  bar on home and in the gallery while browsing.
- **Pictures** (`src/image`, `ui_pics.c`, `scr_viewer.c`): JPEG (progressive too, EXIF orientation), PNG, BMP, GIF
  through stb_image with the module's own memory accounting (no full-size copy, a box filter scaling the rows as they
  come, up to 64 megapixels and a 120 MB budget), thumbnails made by worker threads and cached, a viewer with zoom to
  the picture's own pixels (the part in view decoded again), pan, an info panel and a slideshow; textures written into
  the RSX's local memory in bands, at most 1.25 MB a frame.
- **Playback**: more decoder lead - VP9 up to 1080p 16 pictures, 1440p 13; HEVC 24 / 20 (4K as before) - sized by
  the memory free at the open; sound-only files (music) without a picture block; no write to the HDD on the UI
  thread.
- **UI**: the statistics panel smaller (20-unit numbers, 27-unit lines); the viewer's chrome on scrims dark enough
  for white text on white pictures.
- **A picture too large names its largest size** (TEE's wish, 3 Dec evening): "Bild zu groß (9000 × 9000)" and right
  below it "Höchstens 8000 × 8000 Pixel" - the largest picture of its kind (JPEG's sampling and progressive scan,
  PNG's colour and depth) and aspect that the viewer shows, exact to the pixel; in the gallery under the tile's
  warning sign.
- **A picture right after a video**: the player keeps its picture block for the next video (up to 146 MB); a picture
  that finds no memory for its decode now has it given back (`mp_image_on_low_memory`) - found in the driver's review.
- **Console tests**: a slideshow with music (`MUSIC ... KEEP`, the music's position every second: a stall shows),
  the largest pictures right after a video, `mklong.sh` for three minutes of test music.
- **On the console** (3 Dec, 20:06 - 21:00): VP9 Elden 1440p60 drops 3 pictures in 44 s instead of 33,
  the other targets as V0.0.1 (1080p60 / 1440p60 / 4K30 VP9 and HEVC in real time, A/V within 9 ms); all 50 music
  entries of every format played to their ends; a 12 MP photo shows after 2.0 - 2.2 s, an 8000 x 8000 one after
  6.3 - 6.9 s, the UI at 59.9 - 60 fps meanwhile; the slideshow with music without a gap; files put in by FTP in the
  gallery after at most 1.3 s ([player/docs/TESTING.md](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/TESTING.md)). Found and fixed there:
  - the viewer decoded a thumbnail of its own as the placeholder (1.8 s for 12 MP, 6 s for 64 MP) before the fitted
    picture - now the placeholder only from the cache, the thumbnail made from the fitted picture (0.1 s);
  - the test runs, started in a test slot as `/app_home/...`, took the installed player's data folder - now a run
    with the flag PLAY keeps its data in `/dev_hdd0/tmp/teemp/data`;
  - a playlist line of 25 actions was left out (the limit was 24; now 32); the log's build time is the build's.
- **Also**: the resampler kept the last 72 frames of every stream below 48 kHz (1.6 ms at 44.1 kHz) - found through the
  playback check's new to-the-sample lengths of Ogg Vorbis (leaf 2.5) and fixed; the info screen names V0.0.2's
  formats, libraries and licences.
- Built as seven leaves with acceptance gates (the unlazy method): library, sound files, playback, UI, MP3 / FLAC /
  Vorbis, the picture module, pictures in the app.

## V0.0.1 (2 December 2026)

The first version, started right after the decoder work of the same day (TEE VP9 0.4.12, TEE HEVC 0.2.3).

- **Playback** on TEE's own SPU decoders: VP9 (profile 0) through `tee_vp9` 0.4.12, HEVC Main through `tee_hevc`
  0.2.3 - all six SPEs for the one video playing; sound on the PPU: Opus (libopus 1.5.2 through TEE's Opus block),
  AAC (FAAD2 2.11.2), resampled to 48 kHz, mixed with the UI's sounds. The sound heard is the clock; pictures are drawn
  where the decoder wrote them (RSX, BT.709 / BT.601).
- **Containers**: WebM / Matroska (Cues, or an index by scanning the clusters; lacing; live streams of unknown size),
  MP4 / MOV (also fragmented, with mfra or sidx indexes; 64-bit boxes), IVF, HEVC Annex B. The browser names what it
  cannot play yet (H.264, AV1, MPEG-2, Main 10, VP9 profile 2, AC-3 sound, ...).
- **UI**: a 10-foot design system (night-blue gradient, teal / violet accents, Lato, signed-distance text and icons,
  soft shadows, focus scale and glow), screens start, home (volumes, settings, info), browser with an info card,
  player with its on-screen display and statistics overlay, settings (sounds, volume, statistics, all files,
  language Deutsch / English), info (versions, controls, licences); a sound for every action (move, select, back,
  error, play, toggle, startup).
- **Platform**: PSL1GHT on the PS3 (two PPU threads, the RSX through libgcm and fragment programs in
  NV_fragment_program2 assembly, the audio port, the pad with the console's own confirm button, the XMB's quit and
  overlay events), and a Mac simulator with the same renderer arithmetic (PNG screenshots), a virtual clock and
  scripted input for the tests.
- **Tests**: every part has its own checks (player/tests/*); console runs through a test playlist (the flag PLAY,
  src/ui/ui_test.c) - see [player/docs/TESTING.md](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/TESTING.md).
- Built in eight parts with acceptance gates (the unlazy method): assets, renderer, containers, sound, platform,
  playback, UI, integration.
- **On the console** (2 Dec 2026, evening): the UI at 59.9 fps; 23 container test media to their end, 9 refused with
  their reasons; 1080p60 / 1440p60 / 4K30 VP9 and HEVC in real time ([player/docs/TESTING.md](https://github.com/TheErsysEnding/TEE-Decoder-PS3/blob/main/player/docs/TESTING.md)). Found and fixed there:
  - every Matroska file froze the player while opening: GCC made the EBML float read an `lfs` / `lfd` straight from
    the element's address, and the PPU stops a thread on a floating-point load that is not word-aligned (RPCS3 and
    the Mac do not) - the float now goes through an aligned local;
  - VP9 1440p after HEVC 4K ran out of memory: the 4K picture block was kept - the block now lives in pages of its
    own outside the heap (`mp_big_alloc`) and goes back to the system when it is far larger than the next need;
  - the log no longer writes to the TTY; a watch thread logs where the UI thread stands when it stops for 3 s;
    `PROBE` entries of the test playlist open a container in a thread of their own with the demuxer's steps logged.

