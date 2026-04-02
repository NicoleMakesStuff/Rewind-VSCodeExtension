# Rewind — Contextual Code Intelligence Extension

Rewind is a Visual Studio Code extension that introduces a temporal and cognitive layer to your codebase. It allows developers to record their thought process while coding and replay it later, directly tied to specific lines of code.

---

## Core Idea

Traditional code explains what is written.  
Rewind adds the missing layer:

Why it was written.

By synchronizing audio recordings with code edits, Rewind enables:

- Code reviewers to understand intent
- Developers to revisit their own logic
- Teams to reduce knowledge loss

---

## Key Features

### Thought-Process Recording
Record your voice while coding. Every edit is timestamped and linked to your narration.

### Contextual Audio Sync
Each line of code can have an associated explanation, accessible instantly.

### Line-Based Playback
Select a line and play the explanation recorded at that moment.

### Gutter Icons and Highlights
- Icon appears next to recorded lines  
- Highlighted lines indicate available explanations  
- Hover shows playback option  

### Code Dependency Graph
Visualize how files relate to each other using a network graph.

---

## Commands

Use Command Palette (Ctrl + Shift + P) to access:

### Rewind: Start Thought Recording

Starts recording your voice and tracking code edits.

What it does:
- Initializes a new session
- Starts audio recording using SoX
- Tracks file and line changes with timestamps

---

### Rewind: Stop Thought Recording

Stops recording and saves the session.

What it does:
- Stops audio capture
- Saves:
  - .wav file (audio)
  - .json file (metadata)
- Updates UI (icons and highlights)

---

### Rewind: Play Explanation For This Line

Plays the explanation for the currently selected line.

What it does:
- Finds matching line in latest session
- Opens audio player
- Jumps to exact timestamp

---

### Rewind: Show Code Graph

Displays a visual graph of file dependencies.

What it does:
- Scans project files
- Extracts imports and requires
- Renders interactive graph

---

## Output Structure

After recording, a hidden folder is created:

.rewind/
    171234567890.wav
    171234567890.json

Example JSON:

{
  "sessionId": "171234567890",
  "audioFile": "171234567890.wav",
  "events": [
    {
      "file": "src/App.js",
      "line": 12,
      "timestamp": 2345
    }
  ]
}

---

## How It Works

1. Start recording
2. Code normally
3. Each edit is logged with timestamp
4. Stop recording
5. Rewind links:
   - Code line → timestamp → audio

---

## Requirements

### SoX (Audio Engine)

Rewind uses SoX for recording.

Download:
https://sourceforge.net/projects/sox/

Verify installation:

sox --version

---

## Tech Stack

- TypeScript
- VS Code Extension API
- SoX (audio processing)
- Webview API
- vis-network (graph visualization)

---

## Architecture Overview

- Event Tracking → onDidChangeTextDocument
- Audio Recording → SoX process
- Metadata Storage → JSON
- UI Layer → Decorations and Webview
- Playback Sync → Timestamp mapping

---

## Current Capabilities

- Recording and playback
- Line-level mapping
- Visual indicators (icons and highlights)
- Interactive graph visualization

---

## Future Enhancements

- Auto-play on line click
- Multi-session timeline
- Code evolution heatmap
- Collaborative playback
- Timeline scrubbing UI

---

## Notes

This implementation is part of the Rewind Extension system, combining:

- Code graph visualization  
- Temporal audio mapping  
- Developer cognition tracking  

---

## Author

Built as part of a project exploring:

- Developer experience
- Human-centric programming tools
- Code understanding systems

---

## Final Thought

Rewind makes coding a more cognitive pursuit
