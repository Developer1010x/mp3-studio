# Design

## Flow

```mermaid
flowchart LR
    F[Local MP3 files] --> Q[Queue]
    Q --> E[Editor fields, lyrics, art]
    I[iTunes] --> E
    L[Lyrics.ovh] --> E
    E -->|Save Metadata| F
    Q -->|Export| P[Decode, EQ and effects, encode]
    E -->|tags| P
    P --> O[Exported MP3]
    U[URLs] --> Y[yt-dlp and ffmpeg]
    Y --> T[Optional auto-tag]
    I --> T
    L --> T
    T --> D[Downloaded MP3]
    D -->|optional| Q
```

## Parts

Everything is in `app.py`, in one class, `MP3Studio`.

| Part | Role | Library |
|---|---|---|
| Window, sidebar, four tabs | Interface | CustomTkinter, Tkinter `ttk.Treeview` |
| Tag read and write | ID3 frames | mutagen |
| Fetching | Art, album details, lyrics | requests, Pillow (art preview) |
| Audio processing | EQ, effects, encoding | pydub, NumPy, SciPy, ffmpeg |
| Downloader | Resolve, download, convert | yt-dlp, ffmpeg |
| Packaging | Strictly confined snap | `snap/` |

## Main decisions and trade-offs

| Decision | Gain | Cost |
|---|---|---|
| Single file, single class | Easy to read and run | Interface and logic are coupled; hard to test. Export takes its tags from the editor, which causes the bulk export fault |
| Parallel band-pass EQ (Butterworth, `filtfilt`), adding the scaled band to the original | Simple, no phase shift | The whole track is held in memory; bands overlap at their edges, so gains are approximate |
| Processing in 16-bit PCM, re-encoded at 320 kbps | Simple pipeline | A further lossy generation; boosts can clip (samples are limited to full scale) |
| Speed changed by resampling | No extra dependency | Pitch changes with speed |
| Background threads, updates mostly posted with `after` | Responsive window | Some widgets are still read or changed from worker threads, which Tkinter does not guarantee to be safe |
| Public iTunes and Lyrics.ovh APIs, first result used | No keys | Matches can be wrong; depends on third-party services |
