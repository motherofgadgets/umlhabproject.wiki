# Welcome to the umlhabproject wiki!
## Introduction
This document is meant to provide guidance to anyone using / contributing to the UMass Lowell High Altitude Balloon project software. It is written primarily for undergraduate students who may have little / no experience with computer science, and are operating with extremely limited time or sleep, therefore some information may be repeated or written with explicit instructions. Since this project has passed through multiple teams of students, the aim of this guide is to report what has been learned to save time and reduce repeated errors.

## Project overview
During meteor showers, when the meteors impact the Earth’s atmosphere; they light up and form an ionization trail which fluoresce all the way from the infrared to the ultraviolet and presumably even the x-ray spectrum. Professor Laycock has enlisted the help of students in the physics department to design and build a high altitude balloon to capture images at the mesosphere where the meteorites are visible. These images will be analyzed to determine the chemical composition of the meteors.

A High Altitude Balloon cannot be steered once launched. It travels approximately 30 km high and then eventually the balloon bursts. The payload then descends on a parachute back to Earth. Depending on weather conditions, the craft can be carried up to 450km away from the launch location. For this reason, the payload software needs to be able to broadcast its location back to the ground team.

## Current Status
The HAB software currently has the following capabilities:
Navigation: The software can obtain its GPS coordinates and broadcast them via APRS.
Sensors: The software can obtain sensor data pertaining to atmospheric and gyroscopic data.
Cutter: The software can send a signal to the cutter circuit to cut the payload from the balloon