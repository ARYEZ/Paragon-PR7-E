# Changelog

## 1.4.16

- **Thumbnails show on network drives and shares, as in Explorer.** "Show thumbnails: On this computer only" (the
  default) left out every network drive, so a folder of pictures on a NAS drive showed only icons. Now it leaves out
  only servers PR7-E connects to itself (FTP, SFTP), where each picture would be downloaded. Item counts still skip
  network drives.
- **A picture Qt can't read gets Windows' own thumbnail** instead of the plain icon (some JPEG variants, pictures
  over 80 MB).
- **Any file type with a thumbnail handler gets its thumbnail**, as in Explorer: Affinity (.afphoto), Photoshop,
  fonts, 3D models and so on, when the program that makes them is installed. Types without one keep their icon.

## 1.4.15

- **The family's apps start from the address bar by name**, as `cmd` does: `pr7tm` (or `pr7-tm`) opens PR7-TM with
  a new tab in the folder shown, `pr7w notes.txt` opens that file in PR7-W, and so on for every installed PR7 app
  (and `paragon-photo`). They aren't on Windows' PATH, which is all the address bar looked at.
- The family list knows PR7-FL (the image flasher).

## 1.4.14

- **The header shows the PR7-E mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 1.4.13

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 1.4.12

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 1.4.11

- **Bookmarks the way GNOME Files makes them**: drag folders onto the sidebar and drop them on the **New bookmark** row
  that appears; drag a bookmark up or down to reorder; right-click folders > **Add to Bookmarks**. (Ctrl+D and the
  empty-space menu's Add to Bookmarks still bookmark the folder you're in.)

## 1.4.10

- **Edit in Paragon Photo** in the right-click menu for pictures and layered documents (PSD, PSB, PCRAFT, ORA, XCF,
  KRA, PDN), all selected ones at once, when Paragon Photo is installed.

## 1.4.9

- **WINDOWS DRIVES** in the sidebar (PR7-OS): in a remote desktop session from Windows, the drives Windows shares
  into it (xrdp puts them in ~/thinclient_drives) are one click away, among the drives. Shown only while they're
  there.

## 1.4.8

- The location bar (Ctrl+L): a name typed there is a name in the folder shown, as in Files ("Documents" in your home
  folder opens it). Before, it was looked up in PR7-E's own program folder ("…\\Programs\\PR7-E\\cmd can't be found").
- Like Explorer's address bar, a program typed there starts in the folder shown: "cmd", "powershell", "wt" (Windows
  Terminal, given the folder), "notepad notes.txt".

## 1.4.7

- Restore from Trash (and Undo of a delete) back into a folder only an administrator may change (Program Files, its
  VST3 folder) asks for administrator permission once and puts the items back, as Explorer does. A name that's been
  taken meanwhile gets " (2)", so nothing is overwritten.

## 1.4.6

- In folders only an administrator may change (Program Files, its VST3 folder), Delete, Delete Permanently, Rename
  and New Folder now ask for administrator permission once and do it, as Explorer does. Before, only copying and
  moving could, and deleting there ended in "Access is denied".
- Copying or moving with administrator permission no longer says "Administrator permission wasn't given" after the
  work was done: the folder the two PR7-E processes share was one Python makes private, so the normal PR7-E couldn't
  read what the administrator one wrote. If the results still can't be read, PR7-E checks the disk instead.
- Windows' own "administrator permission" box no longer appears from the Recycle Bin call: PR7-E checks first
  whether Windows lets it delete the item, and asks its own question when it doesn't.

## 1.4.5

- Deleting, moving or renaming a folder no longer asks for administrator permission when a folder inside it is open
  in another tab or expanded in the list view. PR7-E watches those folders for changes, and Windows refuses to move a
  folder while anything inside it is held open (it calls that "access denied"); PR7-E now stops watching them for
  the operation and watches again afterwards, so it deletes as Explorer does.

## 1.4.4

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 1.4.3

- **Copying into protected folders works, as in Explorer.** Program Files (the VST3 plugins folder, for one) refuses
  ordinary programs. PR7-E used to skip those files with "Access is denied". Now it asks once, "You'll need to
  provide administrator permission to copy to this folder", and on Continue (and Windows' own prompt) finishes the copy
  with administrator rights. Replacing or merging over an installed plugin works the same way, and so do moves; a move
  never deletes the original before the copy is done.
- A file another program has open (a plugin loaded in a DAW) still says so: administrator rights wouldn't help.

## 1.4.2

- The family list (`family.py`) knows the four newest Paragon apps: PR7-HX (hex editor), PR7-DB (SQLite browser),
  PR7-UN (uninstaller) and PR7-LN (launcher), so links between the apps and the PR7-U offer find them.

## 1.4.1

- The family's list knows the newest apps (PR7-HB, PR7-FS, PR7-AR, PR7-WM), so links between apps and Check for Updates find them.

## 1.4.0

- **Search with PR7-IS**: a folder's right-click menu, and the folder's empty space, start PR7-IS searching inside that folder (the folder is put in its search box as Everything's path word; type a name after it). Offered when PR7-IS is installed.

## 1.3.0

- **One finish for the whole family.** Choosing OBSIDIAN or AURORA here switches every Paragon app, open ones included (within a couple of seconds), and every app starts in the family's choice.
- In AURORA, group titles and selected rows are dark and readable (they were white on the light finish).

## 1.2.1

- Knows the whole family: PR7-DU, PR7-CB, PR7-IS, PR7-PM and PR7-SM are in its list of family apps (their permanent install IDs), so the family links find them when they're installed.

## 1.2.0

- **More family links** in the right-click menu: **Open in PR7-R** for PDFs (one tab each), **View in PR7-P** for a picture, **Play in PR7-M** for a song or video, when those apps are installed.
- **Check for Updates knows PR7-U**, the family installer. When it's installed, the update window has **Update All in PR7-U**, and a check by hand that finds PR7-E up to date offers to open PR7-U for the rest of the family.

## 1.1.0

- **Check for updates**: a few seconds after starting (at most once a day) PR7-E asks GitHub whether a newer release is out; if so, a note offers What's new, Install Now (downloads with progress, installs over this copy, and PR7-E reopens), Later or Skip This Version. "Main menu > Check for Updates" checks by hand. Only the app's name is sent.
- **Family links**: the right-click menu has Edit in PR7-W (text files), Edit Tags in PR7-L (music and folders) and Open in PR7-Z (archives) when those apps are installed.

## 1.0.0

PR7-E does everything planned from GNOME Files; this is its first permanent release.

- **Show More Options on empty space** (and Shift+F10 with nothing selected): the folder's own Windows menu, with
  Explorer's New submenu (Text Document, Shortcut, Office documents...).
- **Open With**: a submenu of the apps Windows recommends for the file's type (as in Explorer), and Open With Other
  Application… opens Windows' chooser with "Always use this app" (the only way Windows 10 / 11 let a default app be
  changed, on purpose).
- **Properties → Permissions**: the owner, your access (read and write / read only), and Explorer's Read-only and
  Hidden boxes, which change the file at once.

## 0.8.0

- **Progress you can see**, as in Files: the operations panel opens by itself for anything that isn't instant
  (copies, moves to another drive, uploads, compress, extract...), with each operation's bar, "x of y — n seconds
  left" and Cancel; a thin family-gradient bar runs across the window under the header while anything runs; a
  finished operation shows "Finished" for a moment, then the panel closes. Closing the panel keeps it closed until
  those operations end; a click elsewhere closes it.
- Every operation leaves a short note in the corner when it's done ("Moved “Elseworld” to “Backup”"), instant ones
  (a move on the same drive is a rename) included.

## 0.7.1

- Fixed: the mouse's back button acted like a left click. Qt 6 on Windows reports the side buttons of some mice as
  the left button; PR7-E now asks Windows which button is really down (GetKeyState: left up, XBUTTON1 / XBUTTON2
  down) and goes back / forward, swallowing the whole click so nothing is selected, opened or dragged.

## 0.7.0

- **The mouse's back and forward buttons** go back and forward anywhere in the window, as in Files (they were
  swallowed by the views).
- **Network** (Other Locations): the computers Windows sees on the network, as on Explorer's Network page; open one
  for its shared folders (logs in first when it asks, through Windows' IPC$ connection); the path bar has the
  computer as a step and Up goes from a share to its computer to Network.
- **Server folders**: stars (Starred shows them even while not connected), and with Show thumbnails / Count items
  set to Always, picture thumbnails and folder counts, fetched on a second connection so browsing never waits.

## 0.6.0

- **Expand folders in list view** (Preferences, off by default as in Files): folders get an arrow that opens them in
  place, indented; Right / Left open and close (Left inside goes to the folder's row); what's inside works like any
  item (select, copy, rename...) and changes inside show up. The grid keeps showing just the folder.
- **New Document** (empty space's menu, under New Folder): your Windows Templates folder (folders become submenus),
  Empty Document, and Open Templates Folder to add your own; the new file is selected and Rename opens. Undo trashes
  it.
- **Set as Background…** for a picture (Windows' own wallpaper setting).

## 0.5.0

- **Windows network shares**: type \\\\pc\\share (or Files' smb://pc/share) in Connect to Server or Ctrl+L. A share
  that needs a login asks for it and connects the way Map network drive does (Remember keeps the password in
  Windows Credential Manager). Shares you open are listed in the sidebar; eject takes them off and disconnects.
  They're ordinary Windows folders: copy, Trash (or delete when the share has none), search, thumbnails per the
  preference.
- **Search in server folders**, with When and What, on its own connection.
- **Properties for server items**: size (folders counted on the server), modified, permissions.
- **Copy between server folders** and between servers (down to a temporary folder, then up; Files' question on the
  way up); moving between servers deletes the originals after.
- Fixed: uploading to a server didn't refresh the folder shown.

## 0.4.0

- **Connect to Server** (Other Locations): sftp://, ftp:// (TLS when the server has it), ftps://, ftpes://, or just
  a host; recent servers; Files' login question (registered user or anonymous FTP; anonymous refused -> asks);
  "Remember password" keeps it in Windows Credential Manager only. Host keys and untrusted certificates are asked
  about, as Files does. PR7-F's engine.
- Server folders browse like any folder (grid / list, path bar, back / forward, tabs, Ctrl+L with an address);
  connected servers in the sidebar, eject to disconnect.
- Open a file on a server: downloaded to PR7-E's temporary folder and opened with its app.
- Copy / cut and paste, drag and drop, Download to…: between servers and folders both ways, with Files' Replace
  question and the progress pie; a move within one server is a rename.
- New folder, rename (with undo) and delete (for good, after asking: servers have no Trash) on servers.

## 0.3.0

- **Rename several files at once** (Rename… / F2 with more than one selected): Files' "Rename N Files" with a
  template ([Original file name], [1, 2, 3], [01, 02, 03], [001, 002, 003]; numbered by name or date) or find and
  replace; extensions kept; a preview marks names that can't be used (the same as another, taken, not allowed on
  Windows) and Rename waits until all are fine. Swaps work; one Undo puts every name back.
- **Preferences** (Ctrl+,): sort folders before files; open items with a single or double click; show Delete
  Permanently in the menu; search in subfolders; show thumbnails and count items in folders always, on this
  computer only (not network drives) or never.

## 0.2.0

- **Compress…**: Files' dialog (name; .zip, Encrypted .zip, .tar.xz, .7z). .zip and .tar.xz are made by Python;
  .7z and encrypted .zip (AES-256) by PR7-Z's 7-Zip engine (else an installed 7-Zip).
- **Extract Here / Extract to…** for everything 7-Zip reads (zip, 7z, rar, tar.*, iso, cab...); asks for the
  password when there is one. One item at the top comes out as itself, several go in a folder named after the
  archive; taken names get " (2)". Undo trashes what was made.
- **Show More Options** (and Shift+F10): the full Windows right-click menu, with other programs' items (PR7-Z,
  PR7-W, PR7-L, Send to, Defender...). Shift+right-click opens it straight away with Windows' extended items.
- **Thumbnails for videos, PDFs, Office files and HEIC** from Windows' own thumbnail handlers (what Explorer shows).

## 0.1.1

- **Use PR7-E for Folders** (main menu, and an installer option, off by default): double-clicking a folder or drive
  (on the desktop, in shortcuts, in other programs) and Win+E open PR7-E instead of File Explorer. Per user; another
  file manager's setting is kept and put back; unticking it or uninstalling PR7-E returns folders to File Explorer.
  The taskbar, Start and Windows' special places (This PC, Control Panel, the Recycle Bin's window) stay with
  Explorer.
- Fixed: "Open in PR7-E" on a drive opened the drive's current folder instead of its root (Explorer's "C:\\"
  arrives as C:" on the command line).
- The right-click item and the folders switch are separate: turning one off keeps the other.

## 0.1.0

First release: GNOME Files' window and behaviour in the Paragon look.

- Sidebar of places: Recent (Windows' recent items), Starred, Home and its folders (Windows' known folders, so a
  Documents moved to OneDrive is found), Trash, bookmarks (Ctrl+D), drives with eject, Other Locations.
- Header bar: back / forward, the path bar (Ctrl+L to type a path, the folder menu at its end), search, the grid /
  list switch, the operations key with its popover, the main menu.
- Grid view with picture thumbnails (made in the background, cached) and zoom; list view with SIZE, MODIFIED and a
  star column, sorted by clicking the headings; folder item counts; the floating selection label.
- Tabs (Ctrl+T, Ctrl+W, Ctrl+Page Up / Down), shown with two or more; each keeps its own history and selection.
- Search by typing: the folder and every folder in it, any case, accents ignored, with When and What filters and a
  LOCATION column; Open Item Location.
- Copy / cut / paste (Explorer's clipboard format too), drag and drop (same drive moves, another drive copies;
  Ctrl / Shift choose), Move to... / Copy to..., new folder, rename with Files' checks, "name (copy)" when pasting
  into the same folder, and Files' Replace / Merge / Skip / Rename question.
- Delete moves to the Windows Recycle Bin; Trash lists it with Restore and Empty; Shift+Delete deletes for good
  after asking; items that can't go to Trash ask to be deleted.
- Undo / Redo for copies, moves, renames, new folders, Trash and restores.
- Properties: size (folders counted in the background), type, parent folder, dates, free space.
- OBSIDIAN and AURORA finishes; Show Hidden Files (Ctrl+H); Keyboard Shortcuts.
- Installer (per user) with "Open in PR7-E" on Explorer's folder menu.
