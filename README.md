# Solar System Simulation

An N-body simulation of the solar system that integrates the planets' motion
under mutual Newtonian gravity and compares two numerical integration schemes —
**Beeman** and **Euler** — by their accuracy and energy conservation.

Bodies, masses, orbital radii, and simulation settings are read from a plain-text
parameters file. The simulation animates the orbits, measures each planet's
orbital period against literature values, and plots the evolution of the
system's total energy under each integrator.

This is a self-contained physics-simulation project (built from scratch with
NumPy/Matplotlib — no simulation framework). It was originally written as my
final project for the Computer Simulation course at the University of Edinburgh.

## Features

- **Newtonian N-body gravity** with a `Celestial` class holding position, velocity, and acceleration state.
- **Two integrators** — Beeman and Euler — run side by side for comparison.
- **Orbital-period measurement** — detects completed orbits and compares mean periods to literature values (`Orbital Periods (Literature).txt`).
- **Energy-conservation analysis** — tracks total system energy over time and plots Beeman vs Euler, showing Beeman's superior long-term stability.
- **Configurable experiments** — optionally include inter-planet gravitational interactions, or launch a satellite from Earth to Mars.

## Requirements

- Python 3
- `numpy`
- `matplotlib`
- `sigfig`

```sh
pip install numpy matplotlib sigfig
```

## Usage

Run the main simulation:

```sh
python solar_system.py
```

It will prompt for:

- **Filename** — the parameters file without its `.txt` extension (use `Parameters` for the bundled solar-system setup).
- Whether to include the **gravitational influence of planets on each other**.
- Whether to **launch a satellite from Earth to Mars**.

An additional energy-analysis driver is provided in `energy_tester.py`, which
runs the Beeman and Euler simulations and reports how each planet's simulated
orbital period compares to its literature value.

## Parameters file format

`Parameters.txt` lists global settings (iteration count, timestep, gravitational
constant) followed by one block per body (name, mass in Earth masses, orbital
radius in AU, hex colour). Lines beginning with `#` are comments, so bodies can
be commented in or out to change the simulation. Units are astronomical:
distances in AU, masses in Earth masses, time in Earth years.
