# 87546D – The Big Dipper Robot Code

Robot code for our VEX V5 robot, written with [PROS](https://pros.cs.purdue.edu/).

**Season / Game:** [e.g. VEX V5RC – Game Name]
**Robot Name:** [Robot Name]

---

## Table of Contents

- [Features](#features)
- [Hardware](#hardware)
- [Getting Started](#getting-started)
- [Building and Uploading](#building-and-uploading)
- [Project Structure](#project-structure)
- [Controls](#controls)
- [Autonomous](#autonomous)
- [Contributing](#contributing)
- [Team](#team)

---

## Features

- Tank drive
- Intake
- Cascade lift
- Banshee claw
- Passive toggle mechanisms
- Side Hummer mechanism
- Automatic scoring (one button)
- Two autonomous routines, chosen by starting location
- Odometry + PID for accurate autonomous movement, with an inertial sensor for heading

## Hardware

| Component | Port(s) | Notes |
|-----------|---------|-------|
| Left drive motors | 18, 19 | |
| Right drive motors | 16, 17 | |
| Intake | 9 | |
| Banshee claw | 8 | |
| Cascade | 11, 12 | |
| Inertial sensor | 15 | Used for odometry / turning PID |

> Update this table whenever ports change so everyone wires and codes against the same layout.

## Getting Started

### Prerequisites

- [VS Code](https://code.visualstudio.com/)
- [PROS extension for VS Code](https://marketplace.visualstudio.com/items?itemName=sigbots.pros) (installs the PROS CLI and toolchain for you)
- [Git](https://git-scm.com/)

### Clone the repo

```bash
git clone https://github.com/[your-org]/[your-repo].git
cd [your-repo]
```

Open the folder in VS Code. The PROS extension will detect the project automatically.

## Building and Uploading

Using the PROS CLI (in the PROS Integrated Terminal in VS Code):

```bash
pros make          # build the project
pros upload        # upload to the brain
pros mu            # build + upload in one step
pros terminal      # view printed output from the brain
```

Or use the PROS sidebar in VS Code: **Build**, **Upload**, and **Build & Upload** buttons.

To clean a broken build:

```bash
pros make clean
```

## Project Structure

```
.
├── include/          # Header files (.h / .hpp)
│   ├── main.h
│   └── ...
├── src/              # Source files (.cpp / .c)
│   ├── main.cpp      # initialize, autonomous, opcontrol, etc.
│   └── ...
├── firmware/         # Library files (.a) for added templates
├── static/           # Static files (e.g. SD card assets)
├── project.pros      # PROS project config
├── Makefile
└── README.md
```

## Controls

| Input | Action |
|-------|--------|
| Left stick | Left drive (tank) |
| Right stick | Right drive (tank) |
| R1 / R2 | Cascade up / down |
| L1 / L2 | Banshee claw + intake |
| B | Automatic scoring |
| X | Hummer mechanism |
| Y | Banshee lift |

## Autonomous

We have two autonomous routines, selected based on our starting location. Both use odometry, PID, and the inertial sensor.

| Routine | Description | Starting position |
|---------|-------------|-------------------|
| `auton_1` | Scores 3 pins and cups, then changes toggles | [Position, e.g. left] |
| `auton_2` | Scores 3 pins and cups, then changes toggles | [Position, e.g. right] |

Select the routine by [describe how: auton selector on the brain screen, limit switch, etc.].

## Contributing

1. Pull the latest changes: `git pull`
2. Create a branch for your work: `git checkout -b feature/your-feature-name`
3. Test on the robot before merging
4. Commit with a clear message: `git commit -m "Add intake toggle"`
5. Push and open a pull request: `git push origin feature/your-feature-name`

Please don't push untested code directly to `main`. `main` should always be the code we'd be comfortable running at a competition.

## Team

| Name | Role |
|------|------|
| Chris | Building, Strategy, Designer |
| Azaan | Programmer, Sub Builder, CAD |
| Hailey | Notebook, Food Eater #1 |
| Clara | Notebook, Food Eater #2 |
| Ian | Strategy, Rule Master, Dog Eater |
| Dongchan | Driver, Professional Doom Scroller, Wannabe 5'4" Hooper, Ego Master, Pedo |

---

Built with [PROS](https://pros.cs.purdue.edu/). Good luck at competition!
