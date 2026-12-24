<p align="center">
  <img src="screenshots/icon.png" width="112" alt="">
</p>

<h1 align="center">Warren</h1>

<p align="center">
  A fast, native file manager for Windows, macOS and Linux.<br>
  <a href="https://github.com/Aneion-LLC/warren/releases/latest"><b>Download the latest version</b></a>
</p>

<p align="center">
  <img src="screenshots/warren.png" alt="Warren in the Dark theme: a Documents folder in list view, with a text file open in the preview panel">
</p>

## Features

- **Starts instantly.** One small native app. No Electron, no runtime to install.
- **Tabs and dual pane.** Keep folders open in tabs (middle-click a folder to open it in one, Ctrl+Shift+T brings back one you closed), or show two side by side, sized however you like, and copy or move between them.
- **One Warren, many tabs.** Folders and archives you open from File Explorer or a terminal open as a new tab in the Warren that's already open. Rather have a window each? Pick that in Settings.
- **List and icon views** with sortable columns, a proper icon for every kind of file, and thumbnails for pictures and album covers (for videos, PDFs and documents too on Windows and Linux).
- **Recent.** The files and folders you opened lately, at the top of the sidebar. Clear the list or turn it off in Settings.
- **Preview panel** for pictures, text and code, with file details and what's inside folders.
- **Archives, like WinRAR.** Open ZIP, 7z, RAR and TAR files like folders, preview and open what's inside, and extract all of it or just what you pick. Make ZIP, 7z and TAR archives, with a password if you like, and add, rename or delete files inside a zip.
- **Text editor.** Line numbers, syntax colors for common languages, find and replace, go to line, undo and redo. Keeps each file's encoding and line endings, and tells you when the file changed on disk.
- **Picture viewer.** Zoom, pan, rotate, flip and fullscreen, arrow keys to step through the folder, animated GIFs that play, and iPhone photos (HEIC) on Windows. Turned photos save without losing quality. Right-click to copy the picture, set it as your desktop background or move it to the trash.
- **Media player** (Windows and Linux). Music and videos play in Warren's own window, using the codecs your system already has: a seek bar that shows the time under your pointer, 10-second skips, speeds from 0.5x to 2x, repeat, frame by frame, full screen, and album art with the song's title, artist and album. It remembers where you stopped in long videos, shows subtitles, switches sound tracks and works with your keyboard's media keys. Copy a video frame or the album art in one click.
- **Hex viewer** for any other file, even huge ones.
- **Real windows.** Settings, Properties, the trash, every dialog and the viewers open as windows of their own that you can move anywhere.
- **Find things fast.** Filter as you type, press Enter to search every subfolder, or just start typing a name to jump to it. Patterns like `*.pdf` or `IMG_*.jpg` work too, and Back takes you from a folder you opened straight back to your search results. Switch a search to **Contents** to find files by the words inside them (text, code, and Word, OpenDocument, PowerPoint and Excel files), each shown with the line it was found on.
- **Pick with the mouse.** Drag a box around files to select them (hold Ctrl to add more), and Back and Forward return to the same spot in a folder with the same files selected.
- **Drag and drop anywhere.** Between folders, tabs and panes, into other apps and out of them. Drag files straight out of a zip, 7z or RAR and Warren unpacks them on the way. Hold files over a tab or folder and it opens, so you can go deeper before you let go, and a label by the pointer says whether they'll be moved or copied. Big copies run in the background with progress and cancel.
- **Undo.** Ctrl+Z takes back moves, copies, renames and trips to the trash, and Replace keeps the old file in the trash until the new one is safely copied. When something goes wrong, Warren says why in plain words and can try again.
- **Rename many files at once** with numbers, find and replace or added text, and a preview of every new name.
- **Search this PC.** Find any file on your drives in an instant. The list of names stays on your PC and can be turned off in Settings.
- **Trash with restore**, bookmarks, and your drives with free space at a glance.
- **Nine themes and nine accent colors**, from Light and Sand to pure black Midnight. Automatic follows your system.
- **Click to update.** Warren lets you know when a new version is out and installs it for you.
- **Default file manager, if you want.** On Windows and Linux, Warren can open your folders instead of File Explorer or Files, and hand them back anytime. On Linux that includes "Show in folder" from your browser and archives you open from it.

<p align="center">
  <img src="screenshots/icons.png" alt="Icon view with picture thumbnails in the Light theme">
</p>

<p align="center">
  <img src="screenshots/player-video.png" width="63%" alt="Warren's media player showing a video, with the seek bar, skip buttons, volume and speed below it">
  <img src="screenshots/player-music.png" width="34%" alt="Warren's media player playing a song, with its album art, title, artist and album">
</p>

<p align="center">
  <img src="screenshots/viewer-menu.png" alt="The picture viewer's right-click menu: copy image, copy path, rotate, mirror, fit, actual size, full screen, set as desktop background, show in folder and move to trash">
</p>

<p align="center">
  <img src="screenshots/archives.png" alt="A zip file open like a folder, with a picture inside it previewed and Extract buttons above the list">
</p>

<p align="center">
  <img src="screenshots/themes.png" alt="Warren in the Midnight, Sand, Ocean and Forest themes">
</p>

## Download

Grab the file for your system from the [latest release](https://github.com/Aneion-LLC/warren/releases/latest).

| System | File |
| --- | --- |
| Windows 10 and 11 | `Warren-…-windows-x64-setup.exe`, or `…-portable.exe` to run without installing |
| macOS 11 or later, Apple Silicon and Intel | `Warren-…-macos-universal.dmg` |
| Ubuntu 22.04+, Zorin OS 17+ and other Debian-based Linux | `warren_…_amd64.deb` |
| Other Linux (x86_64) | `warren-…-linux-x86_64.tar.gz` |

**Windows.** Warren isn't code-signed yet, so SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

**macOS.** Open the .dmg and drag Warren to Applications. Warren isn't notarized by Apple yet, so the first time, right-click it and choose **Open**.

**Ubuntu and Zorin.** Double-click the .deb, or run `sudo apt install ./warren_*_amd64.deb`. Works on X11 and Wayland (there it runs through XWayland, so files can be dragged to and from other apps).

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+T, Ctrl+W | New tab, close tab |
| F3 | Dual pane |
| Ctrl+L | Type a path |
| Ctrl+F | Filter, then Enter to search subfolders |
| F2 | Rename |
| Delete | Move to trash |
| Ctrl+1, Ctrl+2 | List view, icon view |
| Ctrl+D | Bookmark this folder |
| Ctrl+, | Settings |

In the media player: Space plays and pauses, ← and → skip 5 seconds, ↑ and ↓ change the volume, [ and ] change the speed, and F goes full screen. In the picture viewer, Ctrl+C copies the picture.

On a Mac, use Cmd instead of Ctrl. All shortcuts are in **Menu > Keyboard Shortcuts**.

## Credits

RAR support uses the UnRAR source code by Alexander Roshal. From its license:

> UnRAR source code may be used in any software to handle RAR archives without limitations free
> of charge, but cannot be used to develop RAR (WinRAR) compatible archiver and to re-create RAR
> compression algorithm, which is proprietary. Distribution of modified UnRAR source code in
> separate form or as a part of other software is permitted, provided that full text of this
> paragraph, starting from "UnRAR source code" words, is included in license, or in
> documentation if license is not available, and in source code comments of resulting package.

So Warren can open and extract RAR files, but not make them.
