# VR Classroom

A browser-based VR classroom experience built with A-Frame (WebXR).

## Features
- Single-user VR prototype
- Teacher's desk and whiteboard
- Student desks and chairs
- Works on desktop browsers (WASD + mouse) and VR headsets

## Getting Started

### Prerequisites
- A local web server (Python, Node.js, or VS Code Live Server)
- Modern web browser (Chrome, Firefox, Edge)
- Optional: VR headset for full immersive experience

### Running the Project

**Option 1: Python HTTP Server**
```bash
python -m http.server 8000
```

**Option 2: VS Code Live Server**
1. Install "Live Server" extension
2. Right-click `index.html` → "Open with Live Server"

Then open your browser to `http://localhost:8000`

### Controls
- **Desktop**: WASD to move, mouse to look around, click to enable pointer lock
- **VR Headset**: Natural head tracking, VR controller movement

## Project Structure
```
vr-classroom/
├── index.html              # Main VR scene
├── assets/
│   ├── models/            # 3D models (.gltf, .glb)
│   └── textures/          # Texture images
└── README.md
```

## Development Roadmap

### Phase 0: MVP ✅ (Current)
- [x] Basic room structure (floor, walls, ceiling, door)
- [x] Teacher's desk and whiteboard
- [x] 1 sample student desk with chair
- [x] Camera controls (WASD + look)
- [x] Basic lighting

### Phase 1: Core Environment (Next)
- [ ] Add all 20 student desks in grid layout
- [ ] Add windows on right wall
- [ ] Integrate free 3D models
- [ ] Enhanced VR headset support

### Phase 2: Visual Polish
- [ ] Add textures to surfaces
- [ ] Add 20 student character models
- [ ] Room decorations (posters, clock)
- [ ] Props (books, supplies)

### Phase 3: Interactivity
- [ ] Interactive objects (clickable)
- [ ] VR hand controllers
- [ ] Teleportation system
- [ ] Hover effects

## Free Asset Sources
- **Sketchfab**: https://sketchfab.com/ (filter: Downloadable + Creative Commons)
- **Quaternius**: https://quaternius.com/ (CC0 low-poly assets)
- **Poly Pizza**: https://poly.pizza/ (Google Poly archive)
- **Kenney Assets**: https://kenney.nl/ (CC0)

## Technologies
- **A-Frame 1.4.0**: WebXR framework
- **WebXR API**: Browser-based VR
- **GLTF/GLB**: 3D model format

## Performance Tips
- Target 60+ FPS for comfortable VR
- Keep total scene under 500k triangles
- Use low-poly models
- Compress textures (max 1024x1024)
- Monitor stats panel (top-left corner)

## License
MIT
