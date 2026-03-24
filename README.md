# Music Buddy widget

A small floating widget in the corner of the screen with a little character that dances to music.

---

## Installation (Pop!_OS / Ubuntu)

### 1. Extract the ZIP
```bash
unzip music-buddy.zip
cd music-buddy
```

### 2. Install Node.js (if you do not already have it)
```bash
sudo apt install nodejs npm
```

### 3. Install Electron dependencies
```bash
npm install
```

### 4. Start the widget
```bash
npm start
```

---

## How it works

- The widget appears in the **bottom-right corner** of the screen and stays **always on top**
- It listens to audio and visualizes it with:
- 7 EQ bars at the bottom
- a dancing character that reacts to the bass
- a green halo ring on bass hits
- changing emoji expressions based on volume
- You can **drag** the window to move it
- The **close** button appears on hover in the top-right corner

---

## Tip: use system audio instead of the microphone (PipeWire)

On Pop!_OS with PipeWire, you can set up **loopback** so the widget listens to whatever is currently playing, such as Spotify or YouTube:

```bash
# Install pavucontrol
sudo apt install pavucontrol

# Start the widget, then in pavucontrol:
# open the "Recording" tab -> Music Buddy -> set the source to
# "Monitor of [your sound card]"
```

---

## Start automatically on login

```bash
# Create a .desktop file
mkdir -p ~/.config/autostart
cat > ~/.config/autostart/music-buddy.desktop << EOF
[Desktop Entry]
Type=Application
Name=Music Buddy
Exec=bash -c "cd $HOME/music-buddy && npm start"
Hidden=false
NoDisplay=false
X-GNOME-Autostart-enabled=true
EOF
```

---

## Project structure
```text
music-buddy/
|-- main.js       <- Electron main process (window, position)
|-- preload.js    <- security bridge
|-- index.html    <- widget UI (CSS + Web Audio API)
|-- package.json  <- npm config
`-- README.md     <- this file
```
