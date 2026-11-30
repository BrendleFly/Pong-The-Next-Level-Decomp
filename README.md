# Pong Recompiled

A PC rebuild of Pong: The Next Level (PS1), with rollback netplay through
[Soggy Pigeon](https://github.com/BrendleFly/Soggy-Pigeon).

## Download

Grab the installer from [Releases](https://github.com/BrendleFly/Pong-The-Next-Level-Decomp/releases).
The installer verifies your own legally made disc copy of the game (it is
referenced, never copied or distributed). The zip ships the same build
without the installer.

## Playing the game

Pressing **Alt + F4** closes the game. The window's close button does the same.

## Copying your own disc

The installer asks for a copy of your own game disc: a `.cue` file plus the
`.bin` files it refers to. You need the **US release** of the game (serial
SLUS-808.89). Other regions and revisions are different programs and will
not work.

To copy the disc, use [redumper](https://github.com/superg/redumper), a free
program for Windows, Linux and macOS. Put the disc in an optical drive and
run this, with your own drive letter in place of `E:`:

    redumper disc --drive=E: --retries=100

This produces the `.cue` and `.bin` files. Keep them together in one folder
and point the installer at the `.cue` file. Some drives copy discs more
reliably than others: `redumper --list-recommended-drives` shows the models
redumper supports best. The redumper page has full instructions, including
how drives are named on Linux and macOS.

## Saves

Your save data lives in a virtual PlayStation memory card file:

    %LOCALAPPDATA%\PongRecomp\saves\card1.mcd

It is created on the first save. `card2.mcd` next to it is the second slot.
Copy the file somewhere safe to back up or move your saves.

## Source

The source code is not published here. This repository carries releases only.

## Licences

The game build is for noncommercial use only: it is built on psxrecomp
(PolyForm Noncommercial 1.0.0). The netcode stack (recomp-net) is MIT. See
LICENCES.txt in this repository for the full texts and attributions.
