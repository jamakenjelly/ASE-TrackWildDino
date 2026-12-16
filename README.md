# ASE-TrackWildDino

/twd <species> [level] draws a floating name/level tag above matching wild dinos map-wide (up to 10), falling back to the closest-level match if no exact level exists. Locked to one search at a time - /stop clears the lock so /twd can be run again.

For ARK: Survival Evolved (ArkApi 3.56). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Any player can type `/twd <species> [level]` to show a floating name/level tag above matching wild dinos across the map (up to `MaxResults`, default 10).
- If no dino has that exact level, the closest levels are shown instead.
- Tags refresh every `RefreshSeconds`.
- One search at a time; `/stop` clears it so `/twd` can be used again.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/TrackWildDino/` and run `plugins.load TrackWildDino` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
