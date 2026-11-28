# Two-Body Orbit Simulation

A Python simulation of two bodies orbiting each other under Newtonian gravity.

![Orbit plot](orbit.png)

## What it does

This project models the motion of two masses interacting through gravity. It calculates their positions over time and plots the resulting orbits.

## The physics

The force between the two bodies is given by Newton's law of gravitation:

F = G * m1 * m2 / r²

The simulation steps forward in time using a RK4 integrator to update each body's position and velocity.

## How to run it

1. Download or clone this repository.
2. Install the libraries: `pip install numpy matplotlib`
3. Open `orbital simulation.ipynb` in Jupyter Lab and choose **Run All Cells**.

## Settings you can change

- Masses of the two bodies: m1 and m2
- Starting positions and velocities: r0 for initial position and v0 for initial velocity


## What I learned / next steps

- i learned that a smaller time step gives a more stable orbit that using larger ones 
- i would like to compare the different integrators (eg. RK45, RK23, DOP853, LSODA) and see how the accuracy changes using each one potentially by using the conservation of energy to check it 
