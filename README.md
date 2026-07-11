# Auralib — YouTube Audio Library, pocket edition

A fast, mobile-first web client for browsing YouTube's royalty-free Audio Library — because the real one only lives inside YouTube Studio on desktop.

**5,013 music tracks + 1,714 sound effects**, searchable and filterable, with in-browser preview and one-tap downloads.

## Features

- Search by title or artist
- Music / Sound-effects tabs
- Filter by genre (15 music genres), mood (10 moods), or SFX category (21 categories)
- "No attribution needed" filter (hides CC-BY tracks)
- Sort by popularity, title, or duration
- Tap-to-preview with a docked mini player (scrubbing supported)
- Download button on every track — CC-BY tracks auto-copy the required credit line to your clipboard
- Works great on Android; installable-feeling, no build step, no dependencies

## Deploy on GitHub Pages

1. Create a new repo and upload `index.html` and `tracks.json` to the root.
2. Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / root.
3. Open `https://<you>.github.io/<repo>/` on your phone. Done.

(Any static host works. Locally: `python3 -m http.server` then open localhost — `fetch()` won't run from a `file://` page.)

## Where the data comes from

- **Track metadata** (titles, artists, genres, moods, durations, licenses, popularity): the library dump committed in [operator-name/youtube-audio-library-download-all](https://github.com/operator-name/youtube-audio-library-download-all).
- **Preview streams & downloads**: the Google Drive mirror indexed by [ThibaultJanBeyer/YouTube-Free-Audio-Library-API](https://github.com/ThibaultJanBeyer/YouTube-Free-Audio-Library-API). 4,962 of the 5,013 music tracks matched a mirror file (99%).

## Honest caveats

- The dataset is a **snapshot of the classic Audio Library** (the pre-YouTube-Studio catalog). Tracks YouTube added after that migration aren't in it. The classic catalog is still the bulk of what's in Studio today.
- Sound effects have metadata but no Drive mirror, so their download button falls back to YouTube's legacy `audiolibrary_download` endpoint — that may require being signed in to YouTube, or may no longer work. Music tracks download from the Drive mirror and are reliable.
- Google Drive occasionally rate-limits heavily-accessed files ("quota exceeded"); if a preview fails, try again later or use the download.
- License rules are the artists'/YouTube's, not this app's: tracks marked **CC·BY** require crediting the artist in your video description. The app copies a ready-made credit line whenever you download one.
