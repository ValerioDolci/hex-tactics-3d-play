# hex-tactics 3D — playable demo

Build only. A night-time 3D take on the board of hex-tactics (24 × 14 hexes, 7-hex unit bases),
rendered with three.js r187 on WebGPU and lit by [noctil](https://github.com/lupodevelop/noctil)
(0.1.0-alpha.2): 10 shadowed torches and braziers plus 160 small moving lights.

- Demo: https://valeriodolci.github.io/hex-tactics-3d-play/
- noctil repro, InstancedMesh + per-instance colour + castShadow: https://valeriodolci.github.io/hex-tactics-3d-play/bug-instanced.html

Tap a figure, then a yellow hex. URL options: `?noctil=0` (plain three.js lighting), `?webgl=1`
(WebGL 2 backend), `?lucciole=N` (number of small lights). WebGPU needs a recent Chrome, Edge or Safari 26+.

Third-party licences in `licenses/`: three.js (MIT), noctil (MIT, also available under Apache-2.0).
