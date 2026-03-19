# 🎸 Fretboard Navigator

An interactive guitar fretboard reference guide — built for players who want to **understand** the neck, not just memorize it.

![Standard Tuning](https://img.shields.io/badge/Tuning-Standard%20E%20A%20D%20G%20B%20E-c8922a?style=flat-square) ![Zero Dependencies](https://img.shields.io/badge/Dependencies-None-4ecdc4?style=flat-square) ![Vanilla HTML](https://img.shields.io/badge/Built%20With-HTML%20%2F%20CSS%20%2F%20JS-cream?style=flat-square)

---

## What's Inside

A single `fretboard-guide.html` file — no build step, no dependencies, just open it in a browser.

### Interactive Fretboard
- Click any fret or note button to **highlight every instance** of that note across all 6 strings
- Toggle **"Show all note names"** to reveal every label at once
- Displayed in **standard tab orientation** — high e on top, low E on bottom

### Octave Shapes
Three shapes to find any note's octave instantly:

| Shape | Rule | Strings |
|-------|------|---------|
| **Shape 1** | Same string, +12 frets | All strings |
| **Shape 2** | Down 2 strings, +2 frets | E(6th) → D(4th) · A(5th) → G(3rd) |
| **Shape 3** | Down 2 strings, +3 frets | D(4th) → B(2nd) · G(3rd) → e(1st) |

> Shape 3 adds 1 extra fret because the B string is tuned a half-step lower than the standard 4th interval.

### String Relationship Rules
The core insight: **know E and A, find everything else.**

```
D string fret X  = A string fret X+5    (D open = A@5)
G string fret X  = D string fret X+5    (G open = D@5)
B string fret X  = G string fret X+4 ⚠  (B open = G@4)
High e           = Low E, same fret, +2 octaves
```

### Natural Note Maps
```
E string:  open=E  1=F  3=G  5=A  7=B  8=C  10=D  12=E
A string:  open=A  2=B  3=C  5=D  7=E  8=F  10=G  12=A
```

---

## Usage

```bash
# Just open the file — no server needed
open fretboard-guide.html
```

Or drag it into any browser window.

---

## Why This Exists

Most fretboard charts just show you a map. This one teaches you the **system** — the interval relationships that let you derive any note from the two strings you already know.

---

## Tech

Pure HTML/CSS/JS. No frameworks, no build tools, no npm.  
Fonts via Google Fonts (Bebas Neue + DM Mono + DM Sans).
