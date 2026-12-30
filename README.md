# Wheel distance dashboard for the EEEBot

A MATLAB App Designer app that shows how far each wheel of the EEEBot robot has travelled. University of Nottingham coursework.

## What it does

- Reads lines containing a sample ID and the left and right encoder counts, either live over serial or from a saved text file
- Converts the counts to distance in metres, using 360 counts per wheel turn and a 0.2042 m wheel circumference
- Shows each distance on its own gauge and plots both as the data arrives
- Compares the two sides and shows "Straight", "Turning LEFT" or "Turning RIGHT"

## Running it

Open `app1.mlapp` in MATLAB App Designer. The serial port (COM4, 9600 baud) and the path to the text file are set in `StartButtonPushed`, so change them to match your computer first.
