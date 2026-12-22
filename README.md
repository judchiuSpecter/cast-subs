# cast-subs

A small GUI/CLI tool to cast local video files to a Chromecast (via
[`catt`](https://github.com/skorokithakis/catt)) while selecting which
embedded subtitle track and audio track to use — or supplying your own
external `.srt`/`.vtt` subtitle file.

Chromecast/catt has no built-in way to choose among multiple embedded
subtitle or audio tracks in a video file, or to load an external subtitle
file into the device's own player directly. This tool bridges that gap with
`ffmpeg`/`ffprobe`:

- Extracts the chosen embedded subtitle track to WebVTT (or uses an external
  subtitle file you choose), and passes it to `catt cast -s`.
- If you pick a non-default audio track, it stream-copies (no re-encode,
  near-instant) just that audio track + the video into a temp file before
  casting, since `catt` just streams the raw file to the Chromecast and the
  device decides which audio track to decode (usually the first one).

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
```

### GUI

- **Browse...** picks a video file; subtitle and audio tracks are detected
  automatically with `ffprobe`.
- **Subtitle** dropdown lists embedded subtitle tracks (defaulting to
  English where available) plus an **"External subtitle file..."** option
  that reveals a **Choose File...** button for your own `.srt`/`.vtt`/`.ass`
  file.
- **Audio** dropdown lists embedded audio tracks (defaulting to English
  where available).
- **Device** can be typed manually or picked from **Scan** results.
- **Extract & Cast** does the extraction/remux and starts casting.
- **Stop Stream** stops playback on the selected device at any time.

### Environment variables

| Variable            | Default                         | Purpose                          |
|---------------------|----------------------------------|-----------------------------------|
| `CAST_SUBS_CATT`     | `~/.local/share/catt-venv/bin/catt`, falling back to `catt` on `PATH` | Path to the `catt` executable |
| `CAST_SUBS_DIR`      | `~/Downloads`                   | Default folder shown in CLI/GUI file pickers |
| `CAST_SUBS_DEVICE`   | `TV`                             | Default Chromecast device name   |

## License

MIT
