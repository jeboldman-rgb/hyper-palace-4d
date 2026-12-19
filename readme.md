# Hyper-Palace 4D

A real-time, browser-based 4D architectural walkthrough in a single HTML file, built with pure WebGL2 and custom GLSL shaders.

The application renders a live 3D cross-section of a four-dimensional building. As you walk through the halls, use your **mouse scroll wheel** to rotate the 3D slice into the 4th dimension (`W` axis) — causing solid walls to open up and revealing previously hidden passages.

> **Live Demo:** [https://jeboldman-rgb.github.io/hyper-palace-4d/](https://jeboldman-rgb.github.io/hyper-palace-4d/)

## Key Features

* **Zero Dependencies:** Runs in a single standalone HTML file with no build step or external libraries.
* **4D Raymarching (SDF):** Real-time 4D geometry including walls, arches, fluted columns, and floating 4D sculptures (tesseract and hyper-tori).
* **4D PBR Shading:** Procedural materials (marble, travertine stone, brushed brass, obsidian), soft shadows, Ambient Occlusion, and real-time 4D reflections.
* **4D Collision & HUD:** CPU-side 4D collision detection, live `X, Y, Z, W` coordinates, and an `XW` cross-section angle compass.

## Controls (Desktop Recommended)

| Key / Action | Function |
| :--- | :--- |
| **W, A, S, D** | Walk |
| **Mouse** | Look around |
| **Scroll Wheel** | Rotate 4D cross-section (`XW` plane) |
| **Shift** | Sprint |
| **R** | Reset 4D angle |
| **1 / 2 / 3** | Resolution preset (Fast / High / Ultra) |
| **H** | Toggle HUD |

## Running Locally

1. Download the repository or just the `index.html` file.
2. Open it in any modern browser with WebGL2 support (Chrome, Firefox, Edge, Safari).

## Origin & Transparency

This project was **generated 100% by Google Gemini** as an open experiment. It is shared freely so anyone interested in 4D visualization, GLSL shaders, or WebGL2 raymarching can explore, learn from, and build upon it.

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPLv3)** — see the [LICENSE](LICENSE) file for details.

Anyone is free to use, modify, and build upon this work, provided that **all derivative works and improvements are also released as open source under the same license** — ensuring that neither this project nor anything built on top of it can be locked behind closed source.