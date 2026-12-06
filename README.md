# InariAutoSplitter

Auto splitter for **Inari** (PC), written in [SplitScript](https://github.com/LiveSplit/SplitScript)
for LiveSplit's Auto Splitting Runtime.

## Features

- **Auto start**: starts the timer when gameplay begins and the player can move.
- **Load removal**: pauses game time while scenes are loading.

Auto splitting and auto reset are not implemented yet.

## Usage

1. Open LiveSplit, right-click → Edit Layout → add **Auto Splitting Runtime**.
2. In the layout settings, set the script path to the downloaded `Inari.wasm`
   (or use the built-in auto splitter list once available).
3. Make sure your timing method is set to **Game Time**.

## Building

Open `Inari.split` in VS Code with the SplitScript extension and run
**SplitScript: Build Release**. This produces `Inari.wasm`.

## Credits

Made by asd9176506911298.
