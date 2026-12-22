# karanjiOS 2.0

A desktop operating system that runs entirely in the browser — in **one self-contained `index.html`**.
Open the file (or host it on GitHub Pages) and it boots. No build step, no dependencies.

Made for Karan's birthday.

## What's inside

**Desktop shell**
- Two layouts: **Taskbar** (Windows/KDE style, start menu, centered or left) or **Dock + menu bar** (macOS/GNOME style, magnifying dock)
- Window manager: drag, resize from any edge, **edge/corner snapping**, **snap layouts** on the maximize button, always-on-top
- **Workspaces** (1–9) and **Task View / Mission Control** overview with drag-to-workspace
- Launchpad (Alt+A): every app in one full-screen grid with categories and search
- Status tray / menu-bar extras for things running in the background (music keeps playing after you close Karanify, timers, recording)
- Motion: spring window open from where you clicked, genie minimize, workspace slides, circular theme reveal, wallpaper parallax
- Alt+Tab switcher, universal **search launcher** (apps, files, settings, calculator, web, terminal commands)
- Quick Settings (dark mode, night light, do-not-disturb, full screen, brightness, volume), notification center, calendar
- Login and lock screen, multiple user accounts, sign out / switch user / restart / shut down
- **Edit Desktop** (right-click or long-press): remove or add any app, Home or Trash; also edits the Dock, with undo
- **Lite mode**: drops blur and heavy shadows automatically on slow devices (Settings → Appearance → Performance)
- Light and dark themes, accent colours, wallpapers (built-in or your own images), transparency, corner radius, text size, Windows- or macOS-style window buttons

**Linux-style system**
- Inode filesystem stored in IndexedDB, with **owners, groups, rwx permissions, setuid/setgid/sticky bits, symlinks**, `/tmp`, `/dev/null`
- Real `/etc/passwd`, `/etc/group`, `/etc/shadow` (salted SHA-256), `sudo` group, polkit-style password prompts in the GUI
- Freedesktop-compatible Trash with restore

**Apps**
| App | Highlights |
|---|---|
| KaranShell (Terminal) | bash-like shell: pipes, redirection, `&&`/`||`, variables, `$(...)`, `$((...))`, globs, `if`/`for`/`while`/`case`, functions, scripts, aliases, history, tab completion, tabs, themes; 130+ commands including `ls find grep sed awk sort cut xargs diff chmod chown sudo su passwd useradd usermod top ps kill curl neofetch` |
| Karanplorer (Files) | grid/list views, breadcrumbs, search, drag & drop, cut/copy/paste, rename, Quick Look (Space), properties with permission/owner editor, import from your computer |
| KaranjiFox (Browser) | tabs inside the window, address bar with suggestions, bookmarks, history, back/forward through in-page navigation, Wikipedia reader view, YouTube embedded player, `file://` access to your files. Websites load directly over your own internet connection, with no proxy |
| KChat (Messenger) | WhatsApp-style chat over Karanet: pair with a QR code or invite code, one-to-one and group chats, ticks (sent, delivered, read), typing indicator, replies, delete for everyone, photos, files, voice messages, voice and video calls, safety codes. No servers: devices talk directly on the same Wi-Fi |
| Karan Code (Editor) | tabs, syntax highlighting, find & replace, Markdown and HTML live preview, save as administrator |
| Karan Settings | appearance, taskbar/dock, windows, users & groups, date & time, sound, default apps, storage, backup & restore |
| KaranTop (System Monitor) | processes (end task), live CPU / memory / FPS charts |
| Karangram, Karanify, KaranFlix | gallery and viewer with edits, player with visualizer, video player with playlist |
| KaranCam | photo and video capture with four lenses. **Memoji**: up to five people at once, each with their own 3D character (tap someone to change theirs); copies head pose, blinks and winks, gaze, brows, smiles, grins, pucker and an open mouth; build yours in the editor; sky, camera or coloured backgrounds. **3D Depth**: estimates the distance of every pixel live and turns the picture into a 3D surface you can look around, as a 3D photo, wireframe, low-poly or depth map. **ASCII**: live characters in the video's own colours. Plus classic filters. Everything runs on-device in a background worker: TensorFlow.js and MediaPipe face models (Apache-2.0), MiDaS small encoder (Intel ISL, MIT) with a lighter decoder trained for karanjiOS. Nothing is downloaded or uploaded |
| Karan Runaway | endless runner: Karan (jersey 69) escapes the Fan Club down a three-lane street that keeps getting faster. Dodge Mummy (with a rishta photo and Sharma ji's son on loop), rishta aunties, Dadi demanding pota-poti, flying chappals, a dancing baraat and DULHAN WANTED banners. Aat pops in with "2 rupay ki Pepsi" chants, flips your controls or steals karanjis (tap him to shoo). Getting caught plays "Bhaiya ji fas gaye ladki ke chakkar me", then a black screen: Karan was never seen happy afterwards |
| Need for Karan | pseudo-3D arcade racer with curves, hills, traffic, nitro and engine sound, plus a police pursuit: heat stars, sirens, a rear-view mirror, roadblocks, a helicopter, and BUSTED if the cops close the gap. NFS-style main menu with a Most Wanted mode |
| Super Kario | side-scrolling platformer: Kario uncle stomps meetings and bugs, bumps ? blocks for karanjis and lab potions, dodges managers popping out of pipes ("Quick call?"), and slides down the APPRAISAL flag. Three generated stages per world, NES-style title screen |
| Karan 2048, KaranSweeper, Karanconda | puzzle classics and snake |

Every game opens with its own spoof studio intro (Karanji Arts, Karantendo, Kilo Games), a short loading screen with tips, then a title screen styled after the game it parodies. Click or press any key to skip.
| KaranPaint | brush, pencil, shapes, fill, spray, text, picker, undo/redo, save to Pictures |
| Karan Keep | sticky notes with colors, pins, search, export |
| KaranCalc, KaranClock | standard/scientific; world clock, alarms, stopwatch, timer |

## Getting started

Default account: **karan** (no password — set one in Settings › Users or with `passwd`).
A second account, **guest**, is a standard (non-admin) user.

Useful shortcuts: `Alt+Space` search · `Alt+Tab` switch · `Alt+Q` task view · `Alt+T` terminal · `Alt+E` files · `Alt+L` lock · `Alt+Shift+Arrows` snap.
Use **Quick Settings › Full screen** so the browser lets karanjiOS capture keys like Alt+Tab.

## Notes
- Everything is stored locally in your browser. Use Settings › Storage › Export backup to save a copy.
- KaranjiFox loads sites directly from the web. Sites that forbid being shown inside other pages (most logins, banks, GitHub, big social networks) get a clear card instead of being forced through a third-party proxy.
- Karanet has no server of any kind. Two devices are introduced once by exchanging an invite and a reply code (QR or copy/paste), and connected friends introduce each other after that. Connections are WebRTC data channels (encrypted by the browser), every identity is an ECDSA key that proves itself with a signature, and chats are stored only on the devices in the conversation. After a restart, connect to any one friend who is online to rejoin. Both devices need to be on the same network.
