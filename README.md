# F1 Racing — Apex Rush (Giza GP) Pro

A browser-based 3D Formula 1 racing game built with **Three.js**, **HTML5**, **CSS3**, and **Web Audio API**, set on a golden-hour desert circuit flanked by the Giza pyramids.

**[Play Live Demo](https://heyjarvis99.github.io/F1-Racing-3D/)**

## Key Features

### Visuals & Rendering
* **Procedural Instancing:** Instanced red/white curbs, trackside floodlight poles, and desert palm trees for high frame rates.
* **PBR Textures:** Procedurally generated normal, roughness, and diffuse maps for asphalt, rubber racing lines, desert dunes, and carbon fiber weave.
* **Clear Coat Materials:** `MeshPhysicalMaterial` with clear coat on the F1 bodywork, cockpit canopy, and asphalt sheen.
* **Planar Reflections:** Real-time reflected car pass projected onto the glossy asphalt surface beneath the player car.
* **Emissive Bloom & Volumetric Light:** Additive bloom halos on the sunset sun, rain lights, exhaust flames, and trackside lamps, paired with volumetric god-ray light shafts.
* **Color Grading:** ACES Filmic tone mapping with golden-hour highlights and subtle cool teal shadows.

### Physics & Handling
* **Weight Transfer:** Dynamic chassis pitch (nose dive on braking, rear squat on acceleration/ERS boost) and lateral body roll in corners.
* **Tire Slip & Counter-Steer:** Speed-sensitive lateral grip with rear slip angles, skid marks, tire smoke plumes, and automatic front-wheel counter-steer animation.
* **AI Racing & Collisions:** 5 distinct AI opponent liveries with soft side-to-side collisions, curb sparks, and live position tracking.

### Audio & HUD
* **V6 Turbo-Hybrid Synth:** Procedural Web Audio API engine sound that scales with KM/H and ERS boost.
* **Race Telemetry:** Live speedometer, gear indicator, RPM bar, ERS boost bar, Tire Slip meter, lap/race timer, and track minimap.
* **3 Camera Angles:** Switch between Chase, T-Cam, and Low follow views.
* **5-Red-Lights Launch:** Authentic F1 starting sequence.

## Controls

| Action | Keyboard | Touch / On-Screen |
| :--- | :--- | :--- |
| **Steer Left** | `←` or `A` | `◀ LEFT` |
| **Steer Right** | `→` or `D` | `RIGHT ▶` |
| **Brake** | `Space` | `BRAKE` |
| **ERS Boost** | `Shift` or `E` | `⚡ ERS` |
| **Switch Camera** | `C` | `CAM` button |
| **Toggle Audio** | — | `♫ SOUND` button |

## Run Locally

```bash
git clone [https://github.com/heyjarvis99/F1-Racing-3D.git](https://github.com/heyjarvis99/F1-Racing-3D.git)
cd F1-Racing-3D
python3 -m http.server 8000
