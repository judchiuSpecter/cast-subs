# cast-subs

A small GUI/CLI tool to cast local video files to a Chromecast (via
[`catt`](https://github.com/skorokithakis/catt)) while selecting which
embedded subtitle track and audio track to use — or supplying your own
external `.srt`/`.vtt` subtitle file, or casting with no subtitles at all.

Chromecast/catt has no built-in way to choose among multiple embedded
subtitle or audio tracks in a video file, or to load an external subtitle
file into the device's own player directly. This tool bridges that gap with
`ffmpeg`/`ffprobe`:

- Extracts the chosen embedded subtitle track to WebVTT (or uses an external
  subtitle file you choose, or none), and passes it to `catt cast -s` (or
  omits `-s` entirely for "No subtitles").
- If you pick an audio track other than the one that's physically *first* in
  the file, it stream-copies (no re-encode, near-instant) just that audio
  track + the video into a temp file before casting, since `catt` just
  streams the raw file to the Chromecast and the device always decodes the
  first audio track in the container — it ignores the MKV "default track"
  flag entirely (confirmed by testing), so only track *order* matters. If
  your chosen track is already first, no remux happens at all.
- If the selected audio track has more than 2 channels (5.1, 7.1, etc.), it
  offers to downmix it to stereo AAC before casting. Many Chromecast/TV
  receivers can't decode multi-channel audio at all — playback buffers,
  starts for a second or two, then silently fails back to idle — confirmed
  by testing directly against a Chromecast-builtin TV. This is a real
  re-encode of just the audio (video is still stream-copied), so it takes a
  little time proportional to the file's length, not instant like a pure
  remux.
- (Experimental, available in both CLI and GUI) When downmixing, you can
  also choose to start casting immediately instead of waiting for the whole
  file to re-encode first. This re-encodes to a live HLS stream (`.m3u8`
  playlist + fMP4 segments) served over a small local HTTP server, and
  casts that URL while `ffmpeg` keeps encoding in the background — so
  playback starts within a
  few seconds instead of after minutes. Seeking ahead of what's been encoded
  so far isn't supported (it would just buffer waiting for segments that
  don't exist yet); this is an accepted tradeoff for a faster start.

## Requirements

- Python 3 with [PyGObject](https://pygobject.readthedocs.io/) (`python3-gi`,
  GTK 3) for the GUI — falls back to an interactive CLI if unavailable or no
  display is found.
- [`ffmpeg`/`ffprobe`](https://ffmpeg.org/)
- [`catt`](https://github.com/skorokithakis/catt) on your `PATH`, or set
  `CAST_SUBS_CATT` to its full path (e.g. a venv install).

## Install

```bash
curl -o ~/.local/bin/cast-subs \
  https://raw.githubusercontent.com/<you>/cast-subs/main/cast-subs
chmod +x ~/.local/bin/cast-subs
```

Make sure `~/.local/bin` is on your `PATH`.

## Usage

```bash
cast-subs                 # GUI (GTK), or CLI fallback if no display
cast-subs --cli           # force interactive CLI
cast-subs --gui           # force GUI
cast-subs --stop [dev]    # stop casting on device (default: TV)
cast-subs <video-file>    # CLI mode with file preselected
cast-subs --subs <sub-file> <video-file>  # use an external .srt/.vtt file
cast-subs --tmpdir <dir> ...              # where to put extracted/remuxed temp files
```

### GUI

- **Browse...** picks a video file; subtitle and audio tracks are detected
  automatically with `ffprobe`.
- **Subtitle** dropdown lists **"No subtitles"**, an **"External subtitle
  file..."** option that reveals a **Choose File...** button for your own
  `.srt`/`.vtt`/`.ass` file, and any embedded subtitle tracks (defaulting to
  English where available).
- **Audio** dropdown lists embedded audio tracks (defaulting to English
  where available). A **"Downmix to stereo"** checkbox appears next to it
  whenever the selected track has more than 2 channels, checked by default.
- **Device** can be typed manually or picked from **Scan** results.
- **Temp dir** is where extracted subtitles and audio remuxes are written —
  defaults to `/tmp`, with a **Browse...** button to pick elsewhere (useful if
  `/tmp` is a small RAM-backed `tmpfs` and your video is large).
- **Extract & Cast** does the extraction/remux and starts casting.
- **Stop Stream** stops playback on the selected device at any time.

Generated temp files (extracted subtitles, audio remuxes) are deleted
automatically once a cast ends, whether it finished normally or was stopped —
but note that picking an audio track that isn't already first in the file
triggers a full-length, stream-copy remux of the video, so make sure the temp
dir has enough free space for a copy of the file (same rough size, written
almost instantly since it's `-c copy`, no re-encoding).

### Environment variables

| Variable            | Default                         | Purpose                          |
|---------------------|----------------------------------|-----------------------------------|
| `CAST_SUBS_CATT`     | `~/.local/share/catt-venv/bin/catt`, falling back to `catt` on `PATH` | Path to the `catt` executable |
| `CAST_SUBS_DIR`      | `~/Downloads`                   | Default folder shown in CLI/GUI file pickers |
| `CAST_SUBS_DEVICE`   | `TV`                             | Default Chromecast device name   |
| `CAST_SUBS_TMPDIR`   | `/tmp`                          | Where extracted subtitles / audio remuxes are written |

## License

MIT
