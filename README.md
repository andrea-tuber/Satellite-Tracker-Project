#Satellite Tracker

A Python tool that tracks satellites in orbit, built by a high-school
student to learn programming and orbital mechanics.

Features --------------------------------------------------------------------
-  Print the current position of a satellite (latitude, longitude, altitude)
-  Plot the ground track of one orbit on a world map
-  Live tracking, updating every few seconds
-  Predict passes over a chosen location (e.g. my home in Bologna)
-  Arduino display: Python sends data over serial, Arduino shows it

How it works ----------------------------------------------------------------

Orbital data (TLEs) from CelesTrak is propagated with the SGP4 model
using the Skyfield library.

Setup -----------------------------------------------------------------------

pip install skyfield matplotlib
python tracker.py

What I'm learning -----------------------------------------------------------

For now just basic python, also kudos to Eric Matthes for writing "Python crash course", great book for self-studying.

Credits ---------------------------------------------------------------------

Orbital data: CelesTrak. Libraries: Skyfield, Matplotlib.
