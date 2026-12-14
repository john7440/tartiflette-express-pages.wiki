# Under the hood of Tartiflette Express

[Français](Home) · **English**

[Back to the showcase](https://github.com/john7440/tartiflette-express-pages/blob/main/README.en.md) · [Play](https://john7440.github.io/tartiflette-express-pages/)

## Elapsed time, not the frame count, drives the game

Obstacles are defined by their track, lane, type and the moment they reach the sled. The game calculates encounters from elapsed time and resolves them in order. If a frame is late, the game still accounts for every obstacle it would have crossed. Time spent paused does not count towards the descent. The game also pauses when the tab is hidden, and the player chooses when to resume.

## The track rendering and the game rules are separate

React draws the track in SVG. The rules separately track the sled's lane, jump height, remaining portions and score. Clearing a rock earns **50 points** if the sled is high enough at the moment of the encounter. You cannot jump over a fir tree: change lanes instead. Arrow keys, touch buttons and swipes on the track trigger the same game actions.

## The framing adapts to the screen

The track is drawn in a 3:2 frame. On a tall phone display, the game recalculates the visible area instead of stretching the image. It reveals more sky above the mountains, then crops scenery at the sides without cutting off any of the three lanes. On wider screens, it crops the top of the sky. Speed lines extend to the screen edges.

## A track record is different from a campaign score

You can replay an unlocked track on its own to improve your best score. The campaign total builds up when you start on the first track and choose **Continuer** (Continue) between descents. The game saves records and unlocks in the browser: no account, shared leaderboard or cross-device sync.

## A demo you can play without installing anything

Vite generates the static files served by GitHub Pages. This repository contains the playable build, not the development source. The [music credits (in French)](https://github.com/john7440/tartiflette-express-pages/blob/main/CREDITS.md) list the tracks, their licences and any edits made to the loops.
