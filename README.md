# Bioluminescent Sphere
A zero-clutter, 60fps interactive 3D sphere built in a single self-contained HTML file (sphere.html) with tactile flick inertia, dynamic color shifts, and optional Web Audio API ambient synthesis.
## Features
- 3D Modes: Switch between Particles (Fibonacci sphere), Wireframe (icosahedron + nodes), and Liquid (iridescent contour bands + specular highlight).
- Tactile Spin & Momentum: Click-and-drag or touch-and-swipe with inertia, friction, pointer trails, and expanding ripples.
- Sensory Feedback: Palette shifts across cyan, violet, and amber with velocity, paired with a mute-by-default Web Audio API drone and chimes.
- Minimal Dock: 3-button floating pill (Sound, Mode, Calm) over a #0D0F14 dark background.
## Live Demo (GitHub Pages)
Once Pages is enabled on main (/ root):
https://<YOUR-USERNAME>.github.io/bioluminescent-sphere/sphere.html
## Run Locally
Open sphere.html in a browser, or run a local server:
python3 -m http.server 8080
Then visit http://localhost:8080/sphere.html.
## License
MIT License - see LICENSE.
