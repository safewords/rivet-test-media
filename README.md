# rivet-test-media

The clips [rivet](https://github.com/safewords/rivet-transcoder)'s end-to-end
tests run whole jobs over: every container and codec it reads, two seconds or
less of each, four and a half megabytes in all.

`crates/rivet/tests/media_e2e.rs` in rivet-transcoder reads them. Its CI fetches
the commit named in `.github/ci/test-media.rev` there; `.github/ci/test-media.sh`
does the same on your machine, into `test_media/`.

## The marked clips

Most of these are drawn rather than filmed, and can be checked without a source
to compare with:

- the bottom eighth of each picture is its number, in eight black or white
  cells, most significant bit first: a picture dropped, repeated or out of order
  shows;
- the top quarter flashes white for two pictures at 0.5 s and at 1.5 s, and the
  sound beeps (1 kHz, 80 ms) at the same instants: sound out of step shows;
- under the beeps is a quiet 440 Hz on the left and 660 Hz on the right: swapped
  channels show;
- the colour bars are BT.601 as drawn, and BT.709 where rivet wrote the clip:
  a wrong matrix or swapped planes show.

`manifest.json` says what is in each clip, and the tests hold rivet to it. A
picture's `pixel_format` is what it decodes to.

| Clip | What it is for | Picture | Sound |
|---|---|---|---|
| `h264_aac.mp4` | H.264 and AAC-LC in MP4: the common upload | h264 320x180, 48 frames at 24 | aac |
| `hevc_aac.mp4` | HEVC Main and AAC-LC in MP4 | h265 320x180, 48 frames at 24 | aac |
| `av1_opus.mp4` | AV1 Main and Opus in MP4 | av1 320x180, 48 frames at 24 | opus |
| `vp9_opus.webm` | VP9 and Opus in WebM | vp9 320x180, 48 frames at 24 | opus |
| `vp8_vorbis.webm` | VP8 and Vorbis in WebM | vp8 320x180, 48 frames at 24 | vorbis |
| `mpeg4_mp3.mp4` | MPEG-4 Part 2 and MP3 in MP4 | mpeg4 320x180, 48 frames at 24 | mp3 |
| `prores_alac.mov` | ProRes 422 Proxy and ALAC in a QuickTime movie | prores 320x180, 48 frames at 24 | alac |
| `mpeg2_ac3.mov` | MPEG-2 and AC-3 in a QuickTime movie | mpeg2 320x180, 48 frames at 24 | ac3 |
| `hevc10_eac3.mp4` | HEVC Main 10 and E-AC-3 in MP4 | h265 320x180, 48 frames at 24 | eac3 |
| `av1_10bit_flac.mp4` | AV1 Main at 10 bits and FLAC in MP4 | av1 320x180, 48 frames at 24 | flac |
| `hevc_hdr10.mp4` | HEVC Main 10, BT.2020 and PQ, no sound | h265 320x180, 48 frames at 24 | — |
| `prores_hq_aac.mov` | ProRes 422 HQ, 4:2:2 at 10 bits, and AAC-LC: what an editor exports | prores 320x180, 48 frames at 24 | aac |
| `prores_4444_alac.mov` | ProRes 4444, 4:4:4 at 12 bits with an alpha plane, and ALAC | prores 320x180, 48 frames at 24 | alac |
| `h264_pcm.avi` | H.264 and 16-bit PCM in AVI | h264 320x180, 48 frames at 24 | pcm_s16le |
| `h264_aac.mkv` | H.264 and AAC-LC in Matroska | h264 320x180, 48 frames at 24 | aac |
| `h264_aac.ts` | H.264 and AAC in ADTS in an MPEG transport stream | h264 320x180, 48 frames at 24 | aac |
| `mpeg2_ac3.ts` | MPEG-2 and AC-3 in an MPEG transport stream: broadcast | mpeg2 320x180, 48 frames at 24 | ac3 |
| `mpeg2.mpg` | MPEG-2 in an MPEG program stream, no sound: a DVD's | mpeg2 320x180, 48 frames at 24 | — |
| `h264_aac_640x360.mp4` | 640x360: large enough for the transcoder's video ladder | h264 640x360, 48 frames at 24 | aac |
| `h264_60fps.mp4` | 60 frames a second | h264 320x180, 120 frames at 60 | aac |
| `h264_ntsc.mp4` | 30000/1001 frames a second | h264 320x180, 60 frames at 29.97 | aac |
| `h264_portrait.mp4` | taller than wide | h264 180x320, 48 frames at 24 | aac |
| `h264_rotated.mp4` | stored on its side with a quarter turn in the track header: a phone's | h264 180x320, 48 frames at 24 | — |
| `h264_anamorphic.mp4` | samples wider than tall: 240x180 shown as 320x180 | h264 240x180, 48 frames at 24 | — |
| `h264_odd.mp4` | an odd width and height | h264 321x181, 48 frames at 24 | — |
| `h264_silent.mp4` | no sound | h264 320x180, 48 frames at 24 | — |
| `h264_browser.mp4` | Chromium's MediaRecorder: fragments, frames of uneven length, a header that says 0.05 s | h264 160x96, 56 frames at 28.451 | — |
| `sound.mp3` | MP3 alone | — | mp3 |
| `sound.m4a` | AAC-LC alone | — | aac |
| `sound.flac` | FLAC alone | — | flac |
| `sound.opus` | Opus alone, in Ogg | — | opus |
| `sound.ogg` | Vorbis alone, in Ogg | — | vorbis |
| `bbb_h264_360p_short.mp4` | a film: camera movement, texture, music | h264 640x360, 48 frames at 24 | aac |
| `bbb_vp9_180p_short.webm` | the same film small, VP9 and Opus | vp9 320x180, 48 frames at 24 | opus |
| `empty.mp4` | no bytes at all | — | — |
| `noise.mp4` | random bytes named .mp4 | — | — |
| `cut_short.mp4` | h264_aac.mp4 cut in half: an upload that stopped | — | — |
| `no_index.mp4` | h264_aac.mp4 whose moov is gone | — | — |

## Making them

rivet's own encoders and muxers wrote every byte, except `h264_browser.mp4`,
which Chromium's `MediaRecorder` recorded from a drawing on a canvas. In
rivet-transcoder:

```sh
cargo run --release --features h26x-fallback,av1-sw-fallback \
    --example make_test_media -- OUT_DIR FOOTAGE
```

`FOOTAGE` is any file rivet reads with five seconds of Big Buck Bunny in it.
Commit the result here, then put that commit in rivet's
`.github/ci/test-media.rev`. A clip keeps its name and its meaning once it is
here: add one for a new case rather than changing what an old one shows.

## Credit and licence

`bbb_h264_360p_short.mp4` and `bbb_vp9_180p_short.webm` are two seconds of
*Big Buck Bunny*, (c) copyright 2008, Blender Foundation,
[peach.blender.org](https://peach.blender.org), under the
[Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/)
licence; they were cut, scaled and encoded again. The other clips hold nothing
of anyone else's, and are part of rivet, under its licence.
