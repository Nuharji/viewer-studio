# Changelog

## 0.11.0 — 2026-12-30
- Knowunity design: **its own app icon with Pavi**, the new mascot of the Studio AI (a round blue glow ball with big eyes,
  a waving arm and a star on its antenna) on the lilac tile, with the app's letters as a white badge — in the Dock /
  taskbar; in the window Pavi peeks out of the big logo tile (applogo.js, the same in every app).

## 0.10.0 — 2026-12-12
- New: **the layouts are now really built differently**, not just other corners: **Modern** has one bar for menu and
  options and the tools as a dock below the work area; **CLI** puts the menu as a status line at the bottom (like tmux)
  and starts the options bar with a prompt; **Focus** has one slim bar and the tool rail waits at the left edge until you
  point at it; **Mirrored** has the options bar below the work area; **Proton** shows the menus as a list in a sidebar on
  the left, with the big action button on top. **Custom** combines all of it (menu bar top / bottom / sidebar / pill, one
  or two bars, options bar top / bottom, tool rail left / right / bottom / floating, corners „Pill“). The previews in the
  layout picker show the new structure.
- New: **Knowunity** theme and layout, in the style of the Knowunity app: dark night blue with its lilac accent (dark
  letters on lilac), pill buttons standing on a ledge, the menus as a floating pill tab bar at the bottom, the work area
  and panels as big rounded cards, heavy headings. The app logo follows the theme.

## 0.9.1 — 2026-11-30
- Fixed: with many open tabs the right panel / dock no longer gets pushed out of the window (layouts with the panels beside the work area, e.g. Focus, Proton, Custom).

## 0.9.0 — 2026-11-17
- New: theme **Proton** — dark violet-grey with a violet accent, and the app logo in the violet fade of the Proton apps (menu bar, start page, Dock / taskbar).
- New: layout **Proton** — one calm frame: menu, tool bar, rail and side panels share the frame color without lines, the panels sit on the left, the work area is a rounded sheet inside the frame; roomy, no status bar. Works with every theme.

## 0.8.0 — 2026-11-14
- New: the app logo follows the theme — the logo in the menu bar, the big tile on the start page and, while the app runs, the icon in the Dock (macOS) and the taskbar / window icon (Windows, Linux). CLI themes: black with the accent color and an edge in it; High contrast: black and white with a yellow edge; Graphite: gray with the logo in the app's color; GitHub and Sand: a light card; GitHub Dark, Midnight and Dusk: tinted with the theme; Light and Rosé: the light tile. Dark keeps the usual icon.

## 0.7.0 — 2026-11-05
- New: four more CLI themes with other accent colors — CLI Amber, CLI Cyan, CLI Magenta and CLI White (black, monospace, square, like CLI (Terminal), just not green). Choose them like the other themes (Settings → Appearance or Settings menu → Theme).

## 0.6.0 — 2026-11-05
- New: six themes — Midnight (navy, blue), Dusk (plum, violet), Graphite (neutral gray, orange), High contrast (black, white, yellow — easy to read), Sand (warm beige, terracotta) and Rosé (soft pink, raspberry).
- New: two layouts — **Focus** (roomy, no status bar, bars and panels without lines, the tool rail fades until you point at it) and **Mirrored** (panels on the left, tool rail on the right). Choose them in Settings → Appearance (the themes also in the Settings menu).

## 0.5.0 — 2026-11-05
- New: CLI theme and CLI layout. Theme "CLI (Terminal)": black, phosphor green, monospace, square corners. Layout "CLI": monospace font, compact, square and flat (no shadows) — goes with every theme. Choose them in Settings → Appearance (the theme also in the Settings menu). The layout "Custom" also gets the new option Font → Monospace.

## 0.4.0 — 2026-11-05
- New: own theme and layout for this app. Settings → Appearance → "Only for this app": the theme and layout you choose here stay with Viewer Studio; "Like Studio Hub" (default) keeps it looking like all Studio apps. Also settable in Studio Hub 1.13 → Theme per app.

## 0.3.1 — 2026-11-03
- Fix (macOS): the app no longer asks again and again for access to your Documents folder (or Desktop, Downloads). The app is now signed as a whole, so macOS can remember your answer. After an update, macOS may ask once more.

## 0.3.0 — 2026-10-30
**Photos: sorting out and comparing**
- Grid of the whole folder (G): choose with click or arrows, double click or Enter opens.
- Sort by name, date changed, size or type; filter by kind and by mark. The filter also applies to paging and the slideshow.
- Stars (1–5) and color labels (6–9, 0 removes them), kept in the app: the files stay untouched. A file renamed outside the app loses them.
- Delete puts a file into the system's trash, Ctrl+Z brings it back; copy and move to a folder (nothing is overwritten, a move can be undone too).
- Compare two photos side by side (V, or Ctrl-click in the grid): zoom and moving run together.
- Mirror (H, Shift+H), copy the photo to the clipboard (Ctrl+C), histogram in the info panel. Turning and mirroring are remembered per file.

**Layouts**
- New: Layouts, next to the themes (Settings → Appearance; shared by all Studio apps, any layout goes with any theme). **Adobe** is the look so far; **Modern** has rounded, floating panels and more room; **Custom** is yours: panels and tool rail left or right, density, corners, floating panels, status bar.

**Player**
- Choose the sound track and subtitles of films with several (MKV …), also subtitles inside the film (text ones; picture subtitles from DVD / Blu-ray can't be shown).
- Chapters from the file: list, marks on the time bar, Shift+N / Shift+P.
- Queue with files from any folder: order by dragging, saved between starts, as `.m3u` to save and load (also by dropping it on the window).
- Mini player (Shift+M): the window gets small and stays above the others; Esc goes back.
- Save the A–B part as its own file, without converting (Ctrl+Shift+B); it starts at the key frame before A.
- Even out loudness and boost speech for quiet recordings (until the app closes).
- FFmpeg build ffmpeg-8.1.3-4: WebVTT for subtitles, MP3 / FLAC / Ogg / ADTS for clips (still LGPL only).

**MCP**
- New: MCP server. Started with `--mcp`, Viewer Studio opens no window and lets Claude, ChatGPT and other MCP clients use it: `list_folder`, `photo_info`, `audio_info`, `subtitles`. It only reads; marks and the trash stay with the window. Setup: see README → MCP.

## 0.2.1 — 2026-10-24
- New app icon: the tile now fades from dark at the top left to lighter at the bottom right, like the other Studio apps.

## 0.2.0 — 2026-10-23
- Plays what the WebView can't: MKV, AVI, WMV, ASF, FLV, MPG, VOB, TS / M2TS, 3GP, RM …, HEVC on Windows and Linux,
  AC-3, E-AC-3, DTS, WMA, APE, AIFF … sound, and shows HEIC / HEIF and TIFF photos. A small LGPL-only FFmpeg ships with the
  app: if only the container is the problem the streams are copied (takes seconds), otherwise what can't be played is
  converted once — with the system's H.264 encoder on macOS and Windows, VP8 / Opus on Linux — with a progress card.
  The copy is kept in the cache (at most 4 GB), so the file opens at once the next time; moving on stops the conversion.
- Files the WebView plays as they are (MP4, MOV, WebM, MP3 …) stay untouched.

## 0.1.1 — 2026-10-23
- Start page: the app tile shows the letters "Vw" like the other Studio apps, instead of the whole app icon inside the tile.

## 0.1.0 — 2026-10-18
- First version: photos (JPG, PNG, GIF, WebP, AVIF, BMP, ICO, SVG), videos (MP4, WebM, MOV, M4V, OGV), audio (MP3, FLAC,
  WAV, OGG, Opus, M4A) and 3D models (STL, OBJ, GLB / GLTF, 3MF, PLY) in one viewer with the Studio layout.
- Open files or folders, page through a folder in Explorer order, tabs, drag & drop, recent list, full screen, slideshow.
- Photos: fit / zoom at the mouse / move / rotate; EXIF details with GPS map link.
- Video and audio: own controls, speed, frame by frame, A–B loop, subtitles (.srt / .vtt), still frame as PNG, remembered
  position, tags and cover for music.
- 3D: views, wireframe, PNG of the view, size / volume / surface / triangles for 3D printing.
- Notes per file (with times for video and audio), saved as Markdown.
