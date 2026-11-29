# SRG774 Web Audio Player

[View the Live Site](https://srg774.github.io/audio-visualizer/)

This project is a web-based audio player featuring a custom interface and track controls.
This player is to allow me to host my own music on my website.

## New Track Insert Format

To add new tracks to the library, add an entry to the `tracks.json` file:

```json
{ 
  "title": "New Track Name", 
  "src": "assets/newtrack.mp3",
  "isNew": true 
}
