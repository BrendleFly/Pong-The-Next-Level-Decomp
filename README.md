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
