<div align="center">
    <img src="https://github.com/sepandhaghighi/nanote/raw/main/assets/logo.png" alt="Nanote Logo" width="300">
    <h1>Nanote: Minimal Note App</h1>
    <br/>
    <a href="https://nanote.ir"><img src="https://img.shields.io/badge/demo-nanote.ir-green.svg"></a>
    <a href="https://github.com/sepandhaghighi/nanote"><img alt="GitHub repo size" src="https://img.shields.io/github/repo-size/sepandhaghighi/nanote"></a>
    <a href="https://github.com/sepandhaghighi/nanote"><img src="https://img.shields.io/github/stars/sepandhaghighi/nanote.svg?style=social&label=Stars"></a>
</div>

## Overview

Nanote is a minimal, fast, and lightweight Progressive Web App (PWA) for creating and managing text notes. It provides a clean, distraction-free interface to write, save, load, import, and export notes directly from your browser. Nanote works offline and can be installed on desktop or mobile devices like a native app.

<table>
	<tr> 
		<td align="center">Code Quality</td>
		<td align="center"><a href="https://www.codefactor.io/repository/github/sepandhaghighi/nanote"><img src="https://www.codefactor.io/repository/github/sepandhaghighi/nanote/badge" alt="CodeFactor"></a></td>
		<td align="center"><a href="https://app.codacy.com/gh/sepandhaghighi/nanote/dashboard?utm_source=gh&utm_medium=referral&utm_content=&utm_campaign=Badge_grade"><img src="https://app.codacy.com/project/badge/Grade/444fe0ef735942b898237729a0dc080d"></a></td>
	</tr>
</table>

## Features

- **Minimal Interface** - Focus on your notes without distractions

- **Multiple Notes** - Create, save, and load different text notes

- **Autosave** - Optional automatic saving of your notes while you type

- **Import / Export** - Backup or restore notes as files

- **Flexible Download** - Download the current note in any file format with a custom filename

- **Open Files** - Load text files directly into the editor

- **Copy to Clipboard** - Quickly copy note content

- **Persistent Storage** - Notes remain saved in your browser

- **Remove** - Remove individual notes or all notes safely with confirmation

- **Markdown Preview** - A Markdown preview of your note content

- **Font Customization** - Customize font family, size, and style with automatically saved preferences

## Usage

- **New**: Create a new note

- **Save**: Save the current note

- **Autosave**: Enable automatic saving while typing

- **Copy**: Copy note text to the clipboard

- **Download**: Download the current note as a file

- **Open**: Open and load a text file into the editor

- **Preview**: Toggle Markdown preview mode

- **Import**: Load notes from a `JSON` file

- **Export**: Save notes to a `JSON` file

- **Remove**: Remove the current note

- **Remove All**: Remove all notes

- **Text Appearance**: Customize the editor font family, size, and style using the Text Appearance panel

## Keyboard Shortcuts

The following keyboard shortcuts are available on desktop browsers:

| Action  | Shortcut |
| ------- | -------- |
| Save Note | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>S</kbd> |
| Copy Note | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>C</kbd> |
| Download Note | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>D</kbd> |
| Toggle Markdown Preview | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>M</kbd> |
| Toggle Auto Save | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>A</kbd> |
| New Note | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>N</kbd> |
| Open Note | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>O</kbd> |
| Import Notes | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>I</kbd> |
| Export Notes | <kbd>Ctrl</kbd>/<kbd>Cmd</kbd> + <kbd>Alt</kbd>/<kbd>Option</kbd> + <kbd>E</kbd> |

> [!Note]
> On Windows and Linux, use **Ctrl**. On macOS, use **Cmd (⌘)**.

> [!Note]
> On Windows and Linux, use **Alt**. On macOS, use **Option (⌥)**.

## Local Development

To test Nanote locally, you can use [Ghps](https://github.com/sepandhaghighi/ghps) a minimal GitHub Pages simulator written in pure Python.

Install Ghps:

```console
pip install "ghps>=0.8"
```

Run:

```console
ghps
```

Then open your browser and visit:

```console
http://localhost:9003
```

## Dependencies

- [SweetAlert2](https://sweetalert2.github.io/) v11.26.24
- [Marked](https://github.com/markedjs/marked) v15.0.12
- [DOMPurify](https://github.com/cure53/DOMPurify) v3.0.6
- [Font Awesome](https://fontawesome.com/) v7.2.0

## Issues & Bug Reports

Just fill an issue and describe it. We'll check it ASAP! or send an email to [info@nanote.ir](mailto:info@nanote.ir "info@nanote.ir"). 

- Please complete the issue template