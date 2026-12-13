# SaltOS: Retro VGA 80x25 WebOS

<p align="center">
  <b>A lightweight, retro-styled VGA text-mode operating system that runs entirely inside your web browser.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/VGA-80x25-green.svg" alt="VGA 80x25">
  <img src="https://img.shields.io/badge/Platform-WebBrowser-blue.svg" alt="Web Browser">
  <img src="https://img.shields.io/badge/Sound-Tone.js-orange.svg" alt="Tone.js Sound">
  <img src="https://img.shields.io/badge/License-MIT-lightgrey.svg" alt="License">
</p>

---

## 🌟 Overview

**SaltOS** is a nostalgic, highly immersive retro terminal operating system designed to replicate the look, feel, and charm of classic 80s and 90s computing environments (such as MS-DOS and PC-98) combined with the simplicity of educational, list-based programming models. 

Running entirely in a single, self-contained HTML file powered by modern JavaScript and [Tone.js](https://tonejs.github.io/), SaltOS lets you manage files, perform web searches, play retro audio synthesis, and—best of all—**install and run custom text-based applications** dynamically!

---

## 🚀 Key Features

* **Authentic VGA 80x25 Text Mode**: 
  A precise grid layout featuring classic VGA console palettes, blinking cursors, and retro scanline aesthetics.
* **Scratch-Inspired List File System**: 
  A simple 16-slot memory model where files and data are organized seamlessly, reminiscent of list-based variable management.
* **Dynamic App Installation System (`install`)**: 
  Package and distribute custom games, utilities, and tools as standalone `.txt` or `.salt` files. Features multi-file batch importing and automatic command registration.
* **Robust Application API & ESC Safety**: 
  Developers can write custom interactive apps using a streamlined asynchronous JavaScript API (`vga`, `sound`, `files`, `input`, `getKey`). Users can safely terminate any running app instantly using the `ESC` key.
* **Retro Sound Engine**: 
  Built-in support for simple square/triangle beeps and lush FM synthesis fanfares powered by Tone.js.
* **Free English Web Search**: 
  Integrated live lookup utilizing Wikipedia and DuckDuckGo summaries directly inside the terminal.

---

## 🕹️ Quick Start

1. Open the `index.html` file in any modern web browser.
2. Experience the boot sequence complete with system check logs and startup audio.
3. Type `help` or `?` in the prompt to view available commands.
4. Try typing `apps` to view installed mini-games or type `install` to add new text-based applications.

---

## 📂 Command Reference

| Command | Description |
| :--- | :--- |
| `help` (`?`) | Displays the comprehensive command manual. |
| `install` (`ins`) | Select and load one or more `.txt` app packages into SaltOS. |
| `apps` | Lists all currently installed applications and their slot numbers. |
| `<app_name>` or `<slot_num>` | Launches an installed application by its command name or slot ID. |
| `run <target>` | Explicitly launches an app or utility. |
| `ls` | Displays all files and applications currently in memory slots. |
| `cat <target>` | Outputs the content of a file or app package to the screen. |
| `write <name> <text>` (`w`) | Creates or overwrites a text file (alphanumeric/special names; no digits/'all'). |
| `rm <target>` (`del`) | Removes a file or uninstalls an app by name or slot number. |
| `calc <expression>` (`c`) | Evaluates mathematical expressions safely. |
| `search <query>` (`s`) | Performs a concise English web summary lookup. |
| `dl <target>` | Downloads file(s) locally as `.txt` files (supports ranges or `all`). |
| `up` | Uploads text files from your local computer into memory. |
| `sound <mode>` | Controls audio settings (`on`, `off`, `simple`, `luxury`, `demo`). |
| `color <fg>` | Changes the terminal foreground text color (1-15). |
| `clear` (`cls`) | Clears the VGA terminal screen. |

---

## 📦 Writing Apps for SaltOS

SaltOS applications are plain text files structured with a header block followed by asynchronous JavaScript logic. Here is an example structure:

```text
@app: myapp
@title: My Awesome SaltOS Tool
@version: 1.0
@author: Developer
@desc: A short description of what this app does.
---
vga.clear();
vga.println("Hello from SaltOS App!");
await sleep(1000);
```

### SaltOS API Methods available to apps:
* `vga.clear()`, `vga.color(fg)`, `vga.print(text)`, `vga.println(text)`
* `vga.setCell(row, col, char, fg)`, `vga.drawText(row, col, text, fg)`
* `await input(promptText)`, `await getKey()`, `pollKey()`
* `await sleep(ms)`, `isAborted()`
* `sound.beep(freq, durationSec)`, `sound.playNote(note, duration)`
* `files.write(name, content)`, `files.read(name)`

---

## 🤖 Development & Acknowledgments

SaltOS was conceptualized, structured, and implemented iteratively with the assistance of **Gemini**, Google’s large language model. Gemini aided in architecting the single-file browser emulator, designing the secure asynchronous app runner sandboxing, and creating sample interactive terminal applications like text mazes and utilities.

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.
