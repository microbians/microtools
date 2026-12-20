# microTools

**microTools** is a small macOS menu bar app that hosts little utilities as **plugins**. Turn on only the ones you
need; new tools arrive as new plugins, not as one more app. Get the app at
[microbians.gumroad.com/l/microtools](https://microbians.gumroad.com/l/microtools); more at
[microbians.github.io/microtools](https://microbians.github.io/microtools/).

This repository holds what you need to get and build plugins:

| Folder | What |
| --- | --- |
| `catalog/index.json` | The official plugins microTools offers in Settings › General › More Plugins. Each entry is a plugin's manifest plus its release download and SHA-256. |
| Releases | One release per plugin version (`<id>-<version>`), with the signed, notarized `<id>.microplugin.zip`. |
| `docs/` | [`javascript.md`](docs/javascript.md): the plugin format and the JavaScript API. [`for-ai.md`](docs/for-ai.md): step-by-step instructions so an AI can build a plugin. |
| `sdk/` | MicroKit's interface for Swift plugins. *(coming)* |
| `examples/` | Open example plugins: [`dateStamp`](examples/dateStamp.microplugin), [`notesToFile`](examples/notesToFile.microplugin) (JavaScript). |

## Plugins

A plugin is a `.microplugin` folder installed in `~/Library/Application Support/microTools/Plugins`:

```
mediaGrab.microplugin/
  Contents/
    Info.plist                 Swift plugins: the bundle's id and executable
    MacOS/MediaGrab            Swift plugins: the code, linked against MicroKit
    Resources/
      manifest.json            what microTools shows before loading the code
      main.js                  JavaScript plugins: the code
      thumbnail.png            its picture in Settings › General (1440 × 900; docs/javascript.md › Thumbnail)
      es.lproj/Localizable.strings
```

`manifest.json`:

```json
{
  "id": "mediaGrab",
  "title": "mediaGrab",
  "summary": "Video, MP3 or images from the page in your browser.",
  "symbol": "arrow.down.circle",
  "version": "1.0",
  "kind": "swift",
  "principalClass": "MediaGrab.MediaGrabPlugin",
  "sdk": 1,
  "minApp": "3.0"
}
```

- **Swift plugins** run with microTools' own rights, so microTools only loads Swift plugins signed by microbians.
- **JavaScript plugins** run in a sandboxed JavaScriptCore context and reach the Mac only through the API
  microTools gives them, with the permissions you grant each one: anyone can write them, an AI too.

## Official plugins

| Plugin | What it does |
| --- | --- |
| Hide on Start | Hides the windows apps open at login. |
| Right Click | 17 tools in the right-click menu, in Finder and every other app. |
| Audio Switch | Audio devices, profiles and rules that switch them for you. |
| Media Grab | Video, MP3 or images from the page in your browser. |
| MIDI Link | Bluetooth MIDI devices from the menu bar, and MIDI from one to another. |
| Shot Grab | Text, QR codes and what an image shows, from any part of the screen — and screenshots named by what they show. |
| Color Pick | Pick any color on screen, named and copied in the format you need, or a palette from an image. |
| Keep Awake | Keeps your Mac awake for a while, until you turn it off, or while a rule holds. |
| Desk Clean | A clean desktop for screen sharing, recording or focus. |
| Battery Care | Your Mac's and your Bluetooth devices' battery, from the menu bar. |
| Mac Tweaks | The Mac's hidden settings and repairs, without Terminal. |
| Habit Track | Habits to do a few times a day or a week, marked from the menu bar with one click. |
| Type Drop | Snippets, emoji and GIFs typed in any app. |
| Auto Mount | Mounts your network disks and cloud servers at login, and again whenever they are back on the network. |
| Open Ports | Lists the servers running on your Mac, with their ports, project and uptime, and stops them. |
| Focus Dim | Dims the windows behind the one you are working in. |
| Smooth Scroll | Trackpad-smooth scrolling for mice whose wheel jumps, in its own direction. |
| App Sweep | Finds the files a deleted app left behind, and moves them to the Trash. |
| Image Link | Uploads an image and copies its link, from Finder’s right-click menu, the clipboard or a shortcut. |
| Song Card | The song playing, with its cover, controls and lyrics. |
| Cable Speed | Shows how fast each cable you plug in really is, and lists every port in use with its speed. |
| Window Place | Puts a window back where you want it every time it opens. |
| Library Move | Moves big libraries to an external drive, safely. |
| Mac Clean | Frees the space builds, caches, old versions and agents’ worktrees take. |
| File Convert | Convert files from the right-click menu: images, PDF, comics, audio, video and documents. |
| Image Grid | Turn several images into one: a grid, justified rows, masonry or a strip. |

Made by [microbians](https://microbians.com).
