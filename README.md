# 3D-Printed Hexacopter

A six-rotor drone with a frame I designed in **PTC Creo** and printed on my own 3D printer.

<p align="center">
  <img src="media/in-action.jpg" alt="Assembled hexacopter in action" width="700">
</p>

## Features

- Custom 3D-printed frame with six arms around a central two-plate hub
- Green and black arms, to tell the orientation at a glance
- Raised battery tray above the flight electronics, with strap mounting
- Landing feet with ping-pong balls to soften touchdowns
- Antennas protected by drinking straws
- Editable Creo source files and ready-to-slice STL files

## Gallery

| Top view | Electronics stack | Landing foot |
|:---:|:---:|:---:|
| <img src="media/top-view.jpg" alt="Top view" width="260"> | <img src="media/electronics-stack.jpg" alt="Electronics stack" width="260"> | <img src="media/landing-foot.jpg" alt="Landing foot detail" width="260"> |

## Hardware

| Component | Details |
|---|---|
| Frame | 3D printed, custom design |
| Motors | 6 × brushless motors |
| Drivers | 6 Hovership SimonK 12A ESC |
| Controller | Turnigy |
| Receiver | Turnigy, 6 channels |
| Battery | ZIPPY Compact 2700 mAh, 3S (11.1 V), 25C LiPo |
| Lights | 6 LED strips |
| Landing feet | 6 ping-pong balls |
| Antennas guides | 2 drinking straws |

## Printed parts

Dimensions are the bounding box of each STL, in mm.

| File | Size (mm) |
|---|---|
| `arm_plus.stl` | 25 × 20.3 × 150.9 |
| `top_plate.stl` | 110 × 104.3 × 4 |
| `top_2.stl` | 110 × 103.8 × 3.5 |
| `bottom_plate.stl` | 110 × 112.4 × 5 |
| `bottom_2.stl` | 110 × 111.9 × 4 |
| `battery_top.stl` | 135 × 68 × 3.5 |
| `landing_2.stl` | 41.8 × 45 × 44 |
| `camera.stl` | 50 × 35 × 2 |
| `camera_top.stl` | 72 × 68 × 15 |
| `hover.stl` | 25 × 25 × 2.5 |
| `kk.stl` | 12 × 12 × 4 |

## Repository structure

```
.
├── drawings/
│   ├── CREO/     # Creo parts (.prt) and assembly (assieme.asm)
│   └── stl/      # Meshes for printing
├── media/        # Photos of the build
└── README.md
```
