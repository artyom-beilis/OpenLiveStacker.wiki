# TODO

## Usability Fixes - Small Tasks

### High Priority

- Pinch zoom!
- Allow recovery from big step automatically

### Nice to Have

- Record live stacking video (MJPEG)
- simplify building of calibration frames (keep all info like camera, exposure, frame size etc) in db
- auto tune exposure/gain for flats.
- Save image from live view
- auto fill FOV/Focal Length from astap
- read pixel size from camera if possible
- Use AstroTiff - i.e. add FITS metadata to tiff files  

## Large Tasks

### Written Documentation

- Improve in any way possible

### Create introduction video

Covering multiple topics

### Improve Multi-View/remote access support

Details

- Add option to allow/deny remote access in App UI.
  you don't want others to view your app without your
  knowledge.

- Add port number to Android settings

- Move browser based settings storage to server side
  (for example, defaults, profiles etc) 
  so if you operate remotely your settings aren't going to
  be lost.
  
  Currently I use web-storage to save all config

- Add jpeg quality control so traffic load can be reduced
  for public events

- Create non-control view that has limited capabilities
  and can remotely be switched from live to stacker views
  
  So give user capability to define pin code and only ones
  who logged in can actually modify OLS settings


### Windows support

First of all check if needed at all... main advantage of OLS over SC is web interface, ability to run remotely.

Most critical part of Window support is implementing ALPACA Restful interface to be able to use with ASCOM

- API is REST so should be easy to implement
- Will runs on Linux, Windows and Android

Check feasible to build libgphoto using mingw, check if possible to use mingw with ASI, Touptek SDK or use libgphoto build on Mingw with MSVC build

### Improved Mount Features

- Add dithering support
- Add auto-recenter

### Add reduced ROI for Android camera/smartphone stacking

Since Android FOV is usually limited by eyepiece that creates a circle in the image.

Need to detect it and reduce registration ROI - otherwise stacker will lock on the circle instead of stars.


### Polar Alignment

- At least in SC style

### Recruit FOSS Volunteer Real Web Developer

To make better UI/UX with modern tech


## Done or not needed

- Done
    - Mount support
    - Improve non-tracking Stacking
    - Add black level to asi driver 
    - Auto-Save at least with dynamic mode
- Not needed
    - Fix Field Rotation Calculation does not seems to be nessary

