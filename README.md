# Alekrythae Slideshow

**Version 1.0.0**

A cinematic slideshow application for the **Alekrythae** ecosystem, featuring animated image transitions, music playback, configurable timing, smooth audio fades, and the canonical Alekrythae interface style.

## Folder Structure

```text
Alekrythae-Slideshow-v1.0.0/
├── Slideshow-v1.0.0.alek
├── Alekrythae-Emblem.png
├── README.md
├── Picture/
└── Music/
```

## Setup

1. Put your images in the `Picture` folder.
2. Put your audio files in the `Music` folder.
3. Files may be named `1`, `2`, `3`, `10`, etc. Natural sorting is used.
4. Open `Slideshow-v1.0.0.alek` with **Alekrythae Core-v0.2.0 and above**.
5. Click the Blue Moon to start the presentation.

## Controls

| Key | Action |
|---|---|
| `←` | Previous image |
| `→` | Next image |
| `↑` | Previous music track |
| `↓` | Next music track |
| `Space` | Pause / resume music |
| `F11` | Enter / exit fullscreen |
| `F2` | Exit the application |

## Slide Interval

The application starts in **manual mode every time it opens**.

Click the canonical **Alekrythae emblem** in the upper-left corner to configure the slide interval.

- `0` = manual slide changes
- Any value greater than `0` = automatic slide interval in seconds

## Transition System

The slideshow includes **24 different transition animations** managed by a shuffle-bag system.

- Every animation is used once before any animation can repeat.
- After all 24 animations have been used, the bag is refilled.
- The beginning of the new cycle is kept away from the most recently used animations from the previous cycle.
- Manual and automatic slide changes use the same transition system.

## Music

- Tracks are loaded from the `Music` folder.
- Natural filename sorting is used.
- Track changes use smooth fade-out and fade-in transitions.
- Track names are not displayed on screen.
- Music can be paused and resumed with `Space`.

## Canonical Emblem

`Alekrythae-Emblem.png` remains in the upper-left corner above the slideshow content.

- It is always rendered above the presentation.
- Its brightness and white glow animate continuously.
- Clicking it opens the slide interval control.
- It is explicitly excluded from the slide image list.

## Image and Audio Folders

Supported slideshow images are loaded from:

```text
Picture/
```

Supported music tracks are loaded from:

```text
Music/
```

Keep the canonical emblem in the repository root beside the `.alek` file.

## Release

### v1.0.0

First stable GitHub release of **Alekrythae Slideshow**.
