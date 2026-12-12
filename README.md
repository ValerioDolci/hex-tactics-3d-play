# hex-tactics 3D — playable demo

Build only — source: https://github.com/ValerioDolci/hex-tactics-3d . hex-tactics in 3D at night: the real game rules, AI and characters (24 × 14 hexes,
7-hex unit bases), rendered with three.js r187 on WebGPU and lit by
[noctil](https://github.com/lupodevelop/noctil) (0.1.0-alpha.2).

- 1v1 match against the game's basic AI: https://valeriodolci.github.io/hex-tactics-3d-play/
- Demo 01, free movement on the board: https://valeriodolci.github.io/hex-tactics-3d-play/demo-01.html
- noctil repro, InstancedMesh + per-instance colour + castShadow: https://valeriodolci.github.io/hex-tactics-3d-play/bug-instanced.html

URL options: `?noctil=0` (plain three.js lighting), `?webgl=1` (WebGL 2 backend), `?lucciole=N`
(number of small lights). WebGPU needs a recent Chrome, Edge or Safari 26+.

Third-party licences in `licenses/`: three.js (MIT), noctil (MIT, also available under Apache-2.0).
