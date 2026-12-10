# Requirements

These describe the app as it stands in `app.py`; they were written from the code.

## Purpose

A single desktop window for fixing MP3 tags, adding album art and lyrics, adjusting the sound, and downloading audio as MP3.

## Users

People who keep their own MP3 library, for example to play it in Apple Music or another player. One local user; no accounts.

## Functional requirements

All code references are to `app.py`.

| ID | The app shall | Where in the code |
|---|---|---|
| F1 | Add MP3 files to a queue, select and remove them | `add_files`, `_on_select`, `remove_file` |
| F2 | Read title, artist, album, year, genre, lyrics and art; guess artist and title from `Artist - Title.mp3` | `_load_metadata` |
| F3 | Write those tags to the file as ID3v2.3 | `save_metadata`, `_write_tags` |
| F4 | Accept a local image as album art | `upload_art` |
| F5 | Fetch album, year, genre and art from iTunes | `_fetch_itunes` |
| F6 | Fetch lyrics from Lyrics.ovh | `_fetch_lyrics` |
| F7 | Offer a five-band equaliser (±12 dB) with presets and reset | `_build_eq_tab`, `EQ_PRESETS`, `_apply_eq_preset`, `_reset_eq` |
| F8 | Offer normalise, stereo enhance and speed change | `_do_export_path` |
| F9 | Export one file, or the whole queue, as 320 kbps MP3 | `export_mp3`, `bulk_export`, `_do_export_path` |
| F10 | Download URLs and playlists as 320 kbps MP3, showing progress and a log | `_do_download_all`, `_download_one_track` |
| F11 | Optionally auto-tag downloads and add them to the queue | `_auto_tag_file`, `_add_to_queue` |

Known gap against F9: bulk export tags every file from the editor fields (see [Known issues](../README.md#known-issues)).

## Non-functional requirements

There are no automated tests; every check below is manual.

| ID | Requirement | How it is checked |
|---|---|---|
| N1 | The window stays responsive during fetch, export and download | Run each and move or switch tabs meanwhile; work runs in background threads |
| N2 | Export leaves the source file unchanged when saved elsewhere | Compare the source file's checksum before and after |
| N3 | Network requests for art and lyrics time out | Inspect the `timeout=` arguments on each `requests.get` |
| N4 | No API keys or accounts are needed | Inspect `app.py` for credentials; there are none |
| N5 | The snap is strictly confined | Inspect `confinement` and `plugs` in `snap/snapcraft.yaml` |
| N6 | Runs on Python 3.10 or later (3.13+ needs `audioop-lts`) | Install into a fresh virtual environment and run `import app` |

## Environment

- Source: Python 3.10+, Tkinter, ffmpeg, and the packages in `requirements.txt` (see the [README](../README.md#requirements-source-install-only)).
- Snap: `core22` base, amd64, with ffmpeg bundled.
- Network access for iTunes, Lyrics.ovh and downloads; tag editing and export work on local files.

## Out of scope

- Editing tags in formats other than MP3
- Audio playback or EQ preview
- Saving the queue or settings between sessions
- Cutting, joining or other waveform editing
- A published Snap Store package or binary releases (none exists at the time of writing)
