# Overview
* ZTATP = Z Tool Align with Touch Plate.

Fully automated process that uses a touch plate to calculate 'G10 Znnn' commands that go in your config.g to correctly set the Z alignment for tool-to-tool correct behavior when printing. It also sets the bed-to-tool-zero spacing! 

* TAMV = Tool Alignment with Machine Vision.  

Fully automated process that uses a camera to calculate 'G10 Xnnn Ynnn' commands that go in your config.g to correctly set the X Y alignment for correct tool-to-tool behavior when printing. 

### Requirements
* Rasberry Pi 3B or 4B, with USB attached camera (no Picam at this time).
* Almost any webcam with auto-exposure and the ability to focus within a few centimeters of the lens will work. Logitech C270 is one that is known to have a threaded lens and a case that can be removed and replaced with a printed case. 
* A Duet printer, reachable from the Pi by network, running V2 or V3 firmware
* May run on Duet3+Pi; does NOT require that configuration, run on any Pi. 

## Installation

Follow the installation steps for TAMV [here](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3).  Stop after "Install the DuetWebAPI library". 

## Wiring

* ZTATP requires a conductive touchplate that is fixed to the bed that can be reached by BOTH the nozzle on each and every tool, and by theZ-Probe. This can be slightly (a few mm) above or below the actual printable surface of the bed. 
* The touch plate must be grounded, to any ground in the Duet system. 

* There are two ways to wire the nozzles:
  * Each nozzle has a wire, leading back to a "Y" harness that leads them all into 'io5.in' (or any other endstop connector, if you change the script. 
  * OR
  * You can arrange any number of "spring" mechanisms that contact the nozzle *just before* the nozzle contacts the touchplate. 

