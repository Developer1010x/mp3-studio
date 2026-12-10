# MP3 Studio

A desktop app to edit MP3 metadata, auto-fetch album art & lyrics, and apply EQ before exporting, so your tracks look and sound great in Apple Music.

![Python: 3.10+](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white) ![Packaging: Snap](https://img.shields.io/badge/Packaging-Snap-E95420?logo=snapcraft&logoColor=white) ![Audio: ffmpeg](https://img.shields.io/badge/Audio-ffmpeg-007808?logo=ffmpeg&logoColor=white) [![Licence: MIT](https://img.shields.io/badge/Licence-MIT-2EA44F)](LICENSE)

---

## Features

- **Metadata editor**: Title, Artist, Album, Year, Genre
- **Album art**: upload your own image or auto-fetch from iTunes
- **Lyrics**: auto-fetch from Lyrics.ovh, or paste your own
- **5-Band EQ**: Bass / Low Mid / Mid / High Mid / Treble (±12 dB each)
- **EQ presets**: one-click curves (Bass Boost, Treble Boost, Vocal Boost, Loudness, Podcast, Acoustic, Flat) that set all five bands instantly
- **Extra effects**: Normalize volume, Stereo enhance (stereo files only), Playback speed (0.5× to 2×, which also changes pitch)
- **Bulk downloader**: paste YouTube / SoundCloud / playlist URLs (1000+ sites via yt-dlp) and download as 320 kbps MP3, optionally auto-tagged with metadata, art & lyrics where found
- **Batch queue**: load multiple MP3s and switch between them
- **Bulk export**: apply EQ/effects and export every file in the queue at once
- **Non-destructive EQ**: EQ and effects are only applied on export (do not choose the original file as the destination); Save Metadata edits tags in place

---

## Install

### Snap (Linux): build locally

The app is packaged as a snap but is not yet published in the Snap Store, so build it yourself:

The snap is built for amd64 only.

```bash
sudo snap install snapcraft --classic
snapcraft            # produces mp3-studio_1.0.0_amd64.snap
sudo snap install ./mp3-studio_1.0.0_amd64.snap --dangerous
```

ffmpeg ships inside the snap. The snap is strictly confined, with access to your
home directory, the network, audio playback and the display. For removable drives,
connect that permission yourself:

```bash
sudo snap connect mp3-studio:removable-media
```

In the snap, the downloader's default **Save to** folder is inside the snap's
private directory (under `~/snap/mp3-studio/`). Use **Browse** to choose your real
Downloads or Music folder. The snap does not bundle a JavaScript runtime, which
yt-dlp needs for full YouTube support.

### From source

```bash
git clone https://github.com/Developer1010x/mp3-studio.git
cd mp3-studio
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
pip install audioop-lts          # Python 3.13 or later only
python app.py
```

Install the requirements below first. No API keys are needed.

---

## Requirements (source install only)

- Python 3.10+
- Tkinter (on Debian/Ubuntu: `sudo apt install python3-tk python3-venv`)
- [ffmpeg](https://ffmpeg.org/download.html), required for export and download conversion
- For YouTube downloads, yt-dlp recommends a JavaScript runtime such as [Deno](https://deno.com) plus its helper scripts (`pip install "yt-dlp[default]"`); see the [yt-dlp wiki](https://github.com/yt-dlp/yt-dlp/wiki/EJS)

### Install ffmpeg

**macOS (Homebrew):**
```bash
brew install ffmpeg
```

**Windows:**
Download from https://ffmpeg.org/download.html and add the `bin` folder to your PATH.

**Linux (apt):**
```bash
sudo apt install ffmpeg
```

---

## How to use

1. Click **+ Add MP3 Files** and pick your songs
2. Select a song from the queue on the left
3. Fill in Artist & Title if not already detected from the filename
4. Hit **Auto Fetch All**: pulls album art, album name, year, genre, and lyrics automatically
5. Tweak anything manually (upload your own art, edit lyrics, etc.)
6. Click **Save Metadata** to write tags directly to the MP3
7. Drag the file into Apple Music; it will now show artwork and lyrics

### EQ / Export

1. Go to the **Audio EQ** tab
2. Pick a **Preset** for an instant curve, or adjust the 5 EQ sliders manually (drag up = boost, down = cut)
3. Optionally enable Normalize, Stereo Enhance, or change Speed
4. Click **Export MP3**: saves a new 320 kbps file with EQ applied + metadata embedded
5. Use **Bulk Export** to process the whole queue into one folder (read the warning under Known issues first)

### Download

1. Go to the **Download** tab and paste one URL per line (playlist links are expanded)
2. Choose the **Save to** folder
3. Leave **Auto-tag** and **Add to queue** ticked, or untick them
4. Click **Download All**

Only download material you have the right to copy.

---

## Known issues

- **Bulk Export writes the same tags to every file.** Each exported copy gets the title, artist and other tags (plus lyrics and art, if present) currently shown in the editor, not its own. Use **Export MP3** one file at a time if tags matter.
- Clearing the lyrics box and saving does not remove lyrics already in the file.
- **Save Metadata** shows "Saved" even after a save error has been reported.
- Export and iTunes error messages may fail to appear; if nothing happens, run from a terminal and check the output.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `pydub` can't read MP3 | Install ffmpeg and make sure it's in PATH |
| `No module named 'pyaudioop'` at start-up | Python 3.13 or later: `pip install audioop-lts` |
| Lyrics not found | The song may not be in lyrics.ovh's database; paste manually |
| Album art not found | Try correcting the Artist/Title spelling first |

---

## Documentation

- [Requirements](docs/REQUIREMENTS.md)
- [Design](docs/DESIGN.md)

---

## Licence

MIT; see [LICENSE](LICENSE).

---

Built by **S. Prajwall Narayana** · [Portfolio](https://sprajwallnarayana.vercel.app) · [GitHub](https://github.com/Developer1010x)
