[Uploading README_en-US.md…]()
# KG_Lite_extract · KuGou Lite (KG Lite) audio extraction

[简体中文](README.md) · [繁體中文](README_zh-TW.md) · [English](README_en-US.md)

Extract lossless FLAC from KuGou Lite (KG Lite) lock files **already present on your device**, and write lyrics and covers into the file's tags.

> ⚠️ **Target client: KuGou Lite (KG Lite, `com.kugou.android.lite`)**
> KuGou Standard (`com.kugou.android`) is a different app on a different product line, with
> different audio algorithms and signature checks. This tool does not handle Standard files.

> **This tool cannot download new songs.** It only reads lock files that already exist on your device.
> Keys come from the key store written by the local app, so they only work for content played/downloaded on this device —
> that is inherent to how it works, not a feature limitation.

> **For security research and study only.** This tool provides, downloads and shares no audio resources or key stores,
> and never fetches unauthorized keys over the network.

> **Tip:** technical accuracy is guaranteed only for the Simplified Chinese version. All other languages are
> AI translations.

---

## Download

| Language | File | Notes |
|---|---|---|
| Simplified Chinese | [`KG_Lite_extract_zh-CN.py`](KG_Lite_extract_zh-CN.py) | [`README_zh-CN.md`](README_zh-CN.md) |
| Traditional Chinese | [`KG_Lite_extract_zh-TW.py`](KG_Lite_extract_zh-TW.py) | [`README_zh-TW.md`](README_zh-TW.md) |
| English | [`KG_Lite_extract_en-US.py`](KG_Lite_extract_en-US.py) | this page |

Open the file and use **Download raw file** in the top-right corner.

## Supported formats

| Format | Root required | Notes |
| --- | :---: | --- |
| `.kgm` / `.kgma` | no | Key is in the file header |
| `.vpr` | no | Uses the same payload parsing |
| `.kgg` | yes | Key lives in the on-device key store; root needed to read it |

## Requirements

- Python **3.8+** (Termux on Android)
- **Zero third-party dependencies**
- Root (KernelSU or Magisk) to handle `.kgg`

## Usage

```bash
python3 KG_Lite_extract_en-US.py

# Output to a custom directory (default /sdcard/extract-music, created if missing)
KUGOU_OUT=/sdcard/out python3 KG_Lite_extract_en-US.py
```

Flow:

1. Choose how lyrics/covers are written (embed / sidecar / both)
2. Choose whether to include the lyric translation
3. Automatic root detection
4. Scan common music directories (asks first, never scans the whole disk)
5. List files with colour: **green = extractable, cyan = patchable, red = not processable**
6. Select files to process — supported forms:

   | Form | Meaning |
   | --- | --- |
   | `3` | single |
   | `1-9` | contiguous range |
   | `11,21,24` | several non-contiguous numbers |
   | `1-3,7,9-10` | ranges mixed with single numbers |
   | `all` | everything |

7. Automatically fill in lyrics (KRC cache) and covers (local database), writing them into FLAC tags

## Output location

- Results extracted from **encrypted files** go to `extract-music` (Android: `/sdcard/extract-music`, created if missing)
- **Plain FLAC found during the scan** is patched **in place** — it is not moved and not re-extracted
- The `KUGOU_OUT` environment variable changes the default output directory

## Lyrics and tags

Extracted FLAC gets three lyric tags to cover different players:

| Tag | Content |
| --- | --- |
| `LYRICS` | Timed (LRC) — most players only read this one |
| `UNSYNCEDLYRICS` | Plain text |
| `SYNCEDLYRICS` | Timed (LRC) |

The cover is embedded as well (PICTURE block, 720×720 JPEG), and matching `.lrc` / `.jpg` sidecars can be written.

### About translations

The KRC cache may bundle a translation (and romanization for some songs), but the default is **"original only"** and it
is not written. To include it, choose `2` (original + translation) or `3` (+ romanization) at startup; both then share a
timestamp across two lines, which players show as a secondary line.

## FAQ

**"No ekey for this song in the key store"**
`.kgg` keys only work for content **played/downloaded** in KuGou on this device — the key only exists once the app has
written it into the local key store. Play the song once in the app, then run this tool. This is not a tool limitation but
how `.kgg` itself is designed.

**`.kgg` shows "(no root, cannot extract)"**
Root is required. Normal mode only handles `.kgm` / `.kgma` / `.vpr`.

**The cover was not written**
Covers come from the local database (`kugou_music_phone_v7.db` under `/data/data`). If the database cannot be read, the
cover is skipped and the script **states the reason** for each song (database not copied / title not matched / no image
URL / download failed). Without root in normal mode, covers and album info cannot be read at all, but lyrics are
unaffected.

If the device is offline (airplane mode, DNS unavailable), the script detects it once and skips cover downloads entirely
for that run rather than printing a network error per song. Re-run the same files once online to fill them in.

**Garbled colour escape codes in my terminal**
The terminal does not support ANSI colour escapes. Set `NO_COLOR=1` or pass `--no-color`.

**My player does not show embedded lyrics**

1. Some players do not read embedded lyrics
2. Some players prefer online lyrics by default — turn off "online lyrics / prefer network lyrics" in their settings

## Author

**your-uncle-fun** — project `KG_Lite_extract`

- GitHub: [@your-uncle-fun](https://github.com/your-uncle-fun)
- Copyright (C) 2026 your-uncle-fun

Released under [GPL-3.0](LICENSE). Keep the licence and attribution when redistributing.

## Credits

- Coolapk @SegFault123 — public reverse-engineering notes for .kgg / .kgm
- [Show-o4210/kugou-unlock](https://github.com/Show-o4210/kugou-unlock) — KGM payload algorithm reference (**GPL-3.0**)
- Everyone who has shared reverse-engineering knowledge publicly

## Licence

[GPL-3.0](LICENSE). The KGM payload byte tables inlined in this tool come from the GPL-3.0 project
`Show-o4210/kugou-unlock`, so the whole project is released under GPL-3.0.

## Disclaimer

- For security research and study only;
- Provides, downloads and shares no audio resources or key stores;
- Cannot download new songs — it only reads lock files already on your device;
- Covers come from the local database and lyrics from the local cache; no unauthorized keys are fetched;
- Strictly forbidden for bypassing paywalls or download permissions. Please respect artists and rights holders;
- Delete this tool and all of its output within 24 hours of obtaining it;
- You are solely responsible for any consequences of using this tool.

## Version history

### v1.0

- First public release
