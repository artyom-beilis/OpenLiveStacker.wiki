# TODO


## Large Tasks

### Add Bino-Viewer Support

Add support of display showing images for VR (like Google Cardboard VR) 

### Focuser Support

- 1st stage basic manual focuser control via alpaca/indi
- 2nd stage auto focus

### Improved Mount Features

- Add auto-recenter

### Written Documentation

- Improve in any way possible

### Create introduction video

Covering multiple topics

### Improve Multi-View/remote access support

Details


- Add jpeg quality control so traffic load can be reduced
  for public events

- Create non-control view that has limited capabilities
  and can remotely be switched from live to stacker views
  
  So give user capability to define pin code and only ones
  who logged in can actually modify OLS settings

### Add reduced ROI for Android camera/smartphone stacking

Since Android FOV is usually limited by eyepiece that creates a circle in the image.

Need to detect it and reduce registration ROI - otherwise stacker will lock on the circle instead of stars.

### Nice to Have

- Record live stacking video (MJPEG)
- simplify building of calibration frames (keep all info like camera, exposure, frame size etc) in db
- auto tune exposure/gain for flats.
- Save image from live view
- auto fill FOV/Focal Length from astap
- read pixel size from camera if possible
- Use AstroTiff - i.e. add FITS metadata to tiff files  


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
    - Pinch zoom!
    - Allow recovery from big step automatically
    - Add option to allow/deny remote access in App UI.
    - Add port number to Android settings
    - Move browser based settings storage to server side
    - Windows support
    - Alpaca support
    - Add dithering support

- Not needed
    - Fix Field Rotation Calculation does not seems to be nessary

