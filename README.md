<p align="center">
  <a href="https://otherpad.vercel.app/en/"><img src="assets/hero.webp" width="100%" alt="Otherpad turns a Mac trackpad into a piano, a remote, a mic, an editor and a calculator"></a>
</p>

<h1 align="center">Otherpad</h1>

<p align="center">
  <b>Play your Mac trackpad as a MIDI keyboard. Use it as a control surface for everything else.</b>
</p>

<h3 align="center">
  <a href="https://otherpad.vercel.app/en/">🌐 otherpad.vercel.app</a>
</h3>

<p align="center">
  <a href="https://otherpad.vercel.app/en/"><b>Download for Mac</b></a> ·
  <a href="https://otherpad.vercel.app/en/videos.html">Videos</a> ·
  <a href="https://otherpad.vercel.app/en/questions.html">Questions</a> ·
  <a href="https://otherpad.vercel.app/en/privacy.html">Privacy</a> ·
  <a href="https://github.com/gokerlek/otherpad/issues">Feedback</a>
</p>

<p align="center">
  Free · macOS 14 or later · Apple silicon and Intel · Signed and notarized
</p>

---

Otherpad reads every finger on a MacBook trackpad or Magic Trackpad and maps it to an 8 × 5 grid of tools. One layout is a velocity-sensitive piano that your music software sees as a MIDI device. The others follow the app in front of you: transport keys in a DAW, a frame wheel in a video editor, push to talk in a chat.

<table>
<tr><td align="center" width="50%"><img src="assets/piano.webp" alt="Piano layout: one octave of keys, octave strip, sustain and metronome"><br><b>Piano</b><br>88 keys, chords, sustain, velocity</td><td align="center" width="50%"><img src="assets/music.webp" alt="Music layout: shuffle, favorite, repeat, rewind, play, forward, seek and volume"><br><b>Music</b><br>Transport, seek strip, volume</td></tr>
<tr><td align="center" width="50%"><img src="assets/video-editing.webp" alt="Video editing layout: undo, copy, paste, marker, split clip, frame wheel and play"><br><b>Video editing</b><br>Frame wheel, split, markers</td><td align="center" width="50%"><img src="assets/calculator.webp" alt="Calculator layout: digits on the trackpad"><br><b>Calculator</b><br>Tap digits, draw the operators</td></tr>
</table>

## MIDI

While Otherpad is running, macOS has a virtual CoreMIDI source named **Otherpad**. There is no driver to install and no cable to plug in.

<table>
<tr><td><b>Device</b></td><td>Virtual CoreMIDI source, <code>Otherpad</code></td></tr>
<tr><td><b>Protocol</b></td><td>MIDI 1.0, channel 1</td></tr>
<tr><td><b>Note range</b></td><td>A0 to C8 (notes 21 to 108), one octave under your fingers at a time</td></tr>
<tr><td><b>Polyphony</b></td><td>Chords with several fingers</td></tr>
<tr><td><b>Velocity</b></td><td>28 to 127, measured from finger force on a logarithmic curve. Can be calibrated to your own soft and hard strikes</td></tr>
<tr><td><b>Without Force Touch</b></td><td>Fixed velocity of 96</td></tr>
<tr><td><b>Sustain</b></td><td>CC 64, from the Sustain key or <kbd>Shift</kbd></td></tr>
<tr><td><b>Latency</b></td><td>Measuring force adds about one trackpad frame, 8 to 10 ms</td></tr>
<tr><td><b>Device identity</b></td><td>Keeps the same ID between launches, so music apps remember it</td></tr>
<tr><td><b>Not sent</b></td><td>Pitch bend, mod wheel, aftertouch, MPE</td></tr>
</table>

### Set it up

1. Open Otherpad and switch to the piano layout.
2. In your music app, choose **Otherpad** as the MIDI input.
3. Play. If you hear every note twice, turn off Otherpad's own piano sound.

It also works without a music app, using its built-in piano sound. The metronome runs from 40 to 240 BPM with 1 to 7 beats per bar.

## Dynamic mode

With Dynamic mode on, the layout changes with the app in front. Empty squares stay a normal mouse: slide to move the pointer, rest on a key until it buzzes, then lift to press it.

| When you are in | You get |
| --- | --- |
| **Music recording**: Logic Pro, Ableton Live, FL Studio, Cubase | Undo, record, metronome, back, play, forward |
| **Video editing**: Final Cut Pro, Premiere Pro, DaVinci Resolve, CapCut | Frame wheel, split clip, marker, play, undo, copy, paste |
| **Photo**: Photoshop | Undo, transform, new layer, brush, eraser |
| **Design**: Figma | Undo, copy, duplicate, frame, rectangle, text |
| **Browser**: Safari, Chrome and others | Reload, copy, paste, new tab, reopen tab |
| **Messages**: WhatsApp, Telegram, Slack, Messages | Find, copy, paste, attach, push to talk, new chat |
| **AI chat** | New chat, copy, paste, push to talk, send |
| **Code**: Xcode, VS Code, Cursor | Undo, copy, paste, find, run, stop |
| **Spreadsheets**: Excel, Numbers | Undo, copy, paste, add row, sum, filter |
| **Writing**: Pages, Word, Notes | Undo, copy, paste, save, find, cut |
| **Finder** | Undo, copy, paste, new folder, downloads, quick look |
| **Listening and watching**: Music, Spotify, YouTube, QuickTime, VLC | Play, seek, volume and more |
| **Calls**: Google Meet, Zoom, Teams | The trackpad stays a mouse |

You can choose which layout each kind of app gets, or build your own by dragging tools onto the grid.

### Frame wheel

Rest a finger on the wheel until it buzzes, then draw a circle. Clockwise goes forward, counterclockwise goes back, and one full turn is 24 frames. Turning fast jumps 10 frames in Final Cut Pro, 5 frames in Premiere Pro and one second in DaVinci Resolve. It uses each editor's default keyboard shortcuts.

## Gestures

| Gesture | Result |
| --- | --- |
| Rest two fingers, then lift | Copy |
| Rest three fingers, then lift | Paste |
| Rest four fingers, then lift | Delete the selected text |
| Hold the top right corner for 1 second | Hide or show the tools |
| Double-tap the top right corner | Shrink to a small bar |
| Hold <kbd>⌘</kbd> | The whole trackpad is a mouse until you let go |
| Hold <kbd>⌘</kbd> in a text box | Open Snippets, your list of ready-made texts |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>M</kbd> | Hide or show the tools from the keyboard |
| <kbd>⌃</kbd> <kbd>⌥</kbd> <kbd>N</kbd> | Show the map of the current keys |

Copy, paste and delete work in every layout except the piano and the calculator.

## Install

1. Download the DMG from **[otherpad.vercel.app](https://otherpad.vercel.app/en/)**.
2. Drag Otherpad to Applications and open it.
3. Turn on the Mac permission if you want shortcuts, seeking and app-aware keys.

The interface is in English and Turkish. It opens in your Mac's language, and you can change it in the **Trackpad and shortcuts** tab.

Otherpad checks for new versions and can install them itself. Updates are signed, and one with a wrong signature is not installed.

### What needs permission

| Works without it | Needs the Accessibility permission |
| --- | --- |
| Piano, MIDI, metronome, volume | Copy, paste, seeking, typing digits, closing windows, recognizing the site in your browser |

On macOS 27.3 and later this permission is called *System & App Protection Override*. Click plus, add Otherpad, then choose *Bypass System Protections*. Your Mac may call it *Override System Protections*.

## Privacy

- No account, no ads, no usage tracking.
- Goes online for two things only: checking for updates, and fetching the icon of a website key you add.
- Calculator handwriting is read on your Mac.
- Does not look inside password fields.
- Snippets are stored unencrypted on your Mac, so keep passwords out of them.

Read the full [privacy page](https://otherpad.vercel.app/en/privacy.html).

## Compatibility

<table>
<tr><td><b>macOS</b></td><td>14 or later. Developed and tested on macOS 27 with Apple silicon</td></tr>
<tr><td><b>Trackpad</b></td><td>Built-in MacBook trackpad or Magic Trackpad. Velocity needs Force Touch</td></tr>
<tr><td><b>External display brightness</b></td><td>Apple silicon and a display with DDC/CI turned on</td></tr>
</table>

Using an Intel Mac or an earlier macOS? [Tell me how it runs](https://github.com/gokerlek/otherpad/issues).

### Good to know

- The pointer stays still while your fingers are on the piano.
- Three and four finger system gestures can trigger while you play chords. You can turn them off in System Settings.
- If you connect a new trackpad while Otherpad is open, restart the app.

## Questions

<details>
<summary><b>Can I use my MacBook trackpad as a MIDI keyboard?</b></summary>
<br>

Yes. Open the piano layout in Otherpad and choose "Otherpad" as the MIDI input in your music app. You do not need a separate keyboard.
</details>

<details>
<summary><b>Is it useful for teaching music online?</b></summary>
<br>

Yes. You can show notes and chords without carrying a MIDI keyboard, and the metronome is built in.
</details>

<details>
<summary><b>Is it open source?</b></summary>
<br>

No. Otherpad is free to download. This repository is for documentation and feedback and does not contain the source code.
</details>

More answers are on the [questions page](https://otherpad.vercel.app/en/questions.html).

## Feedback

Found a bug, or want keys for another app? [Open an issue](https://github.com/gokerlek/otherpad/issues). Your macOS version, Mac model and trackpad help a lot.

---

<p align="center">
  <a href="https://otherpad.vercel.app/en/"><img src="assets/icon.png" width="64" alt="Otherpad icon"></a><br>
  <a href="https://otherpad.vercel.app/en/"><b>otherpad.vercel.app</b></a>
</p>
