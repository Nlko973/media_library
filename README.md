# Media Library

[Русский README](README.ru.md)

A local photo and video manager built with Electron. The application stores files alongside the project and helps organize them using categories, tags, and favorites.

> **Language notice:** The application interface is in Russian.

## Quick Start on Windows

Double-click `Start.bat` in the project root. The script checks dependencies and launches the application automatically.

Alternatively, use PowerShell:

```powershell
.\run.ps1
```

## Manual Setup

```powershell
npm.cmd install
npm.cmd run start
```

## Data Storage

- Media files: `programm/data/photos` and `programm/data/videos`
- Metadata: `programm/metadata.json`
- Thumbnails: `thumbnails` subdirectories within the photo and video storage directories

## Features

- Import individual files or an entire folder
- Organize photos and videos into categories
- Tag-based search and exclusion of selected tags
- Favorites, description editing, and file deletion
- Image and video thumbnails

## Packaging

To build a standalone `.exe`, an `electron-builder` configuration can be added.
