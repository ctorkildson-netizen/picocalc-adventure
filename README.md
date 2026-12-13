# Colossal Cave Adventure on PicoCalc

A port of **Colossal Cave Adventure** -- Eric S. Raymond's
[Open Adventure](https://gitlab.com/esr/open-adventure), the 430-point
"Adventure 2.5" descended directly from Crowther & Woods -- to the
[PicoCalc](https://www.clockworkpi.com/product-page/picocalc) handheld,
running on the RP2350. Built on the same PDCurses-on-PicoCalc backend as
[picocalc-empire](https://github.com/ctorkildson-netizen/picocalc-empire)
and Blair Leduc's [picocalc-rogue](https://github.com/BlairLeduc/picocalc-rogue).

> **Alpha release.** It boots, plays and saves on real hardware, but has had
> one tester and a short play session. Reports on the ClockworkPi forum are
> very welcome.

## Installing

You need a PicoCalc with a **Pico 2 / Pico 2 W (RP2350)** module and Blair
Leduc's [picocalc-shell](https://github.com/BlairLeduc/picocalc-shell).

1. Download `adventure.uf2` from the
   [latest release](https://github.com/ctorkildson-netizen/picocalc-adventure/releases/latest).
   `MD5SUMS.txt` beside it lets you check the download.
2. Copy it into `/pico2-apps/` on the PicoCalc's SD card.
3. At the shell, type `adventure`.

## Playing

Type commands of one or two words (`east`, `get lamp`, `xyzzy`).

- `save` writes your game to a file in `/adventure/` on the card, named
  whatever you type at the prompt, and ends the game. To carry on, start
  Adventure and type `resume`, then the same name.
- **Ctrl+Esc** or **Esc** asks whether to leave without saving; **y**
  goes back to the shell, anything else carries on.
- **Shift+F5** takes a screenshot, saved in `/screenshots/` on the card.

## What's different on the PicoCalc

- The game's messages were written for ~70-column terminals; on the PicoCalc's
  64-column screen they are re-flowed paragraph by paragraph at word
  boundaries. The handful of deliberately laid-out messages (lines that start
  with spaces) are kept exactly as written.
- No command-line options and no readline history; input is line-at-a-time
  through curses.

## Building

    git clone --recursive https://github.com/ctorkildson-netizen/picocalc-adventure
    cd picocalc-adventure
    cmake -S . -B build          # needs the Pico SDK (2.3.x) and an ARM toolchain
    cmake --build build          # gives build/adventure.uf2

`pc/` holds a desktop build (PDCurses SDL2 backend) used to test game logic
off-device.

## Credits

- **Colossal Cave Adventure**: Will Crowther and Don Woods (1977, 2005).
- **Open Adventure**: Eric S. Raymond (2017), BSD 2-clause -- see `COPYING`.
- **PDCurses**: William McBrine and contributors (public domain).
- **PicoCalc driver kit and PDCurses backend pattern**: Blair Leduc
  ([picocalc-text-starter](https://github.com/BlairLeduc/picocalc-text-starter), MIT),
  and his [picocalc-shell](https://github.com/BlairLeduc/picocalc-shell).
- **PicoCalc port**: Chris Torkildson, 2026, with Claude's help.
