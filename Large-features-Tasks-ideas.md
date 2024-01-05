## Improve Multi-View/remote access support

Details

- Add option to allow/deny remote access in App UI.
  you don't want others to view your app without your
  knowledge.

- Move browser based settings storage to server side
  (for example, defaults, profiles etc) 
  so if you operate remotly your settings aren't going to
  be lost.
  
  Currently I use webstorage to save all config

- Add jpeg quality control so traffic load can be reduced
  for public events

- Create non-control view that has limited capabilities
  and can remotly be switched from live to stacker views
  
  So give user capability to define pin code and only ones
  who logged in can actually modify OLS settings
  
  
## Fix Field Rotation Calculation

Also OLS calculates field rotation for AZ Mounts it isn't good enough in some cases (probably to various alignment issues)
So registration of rotation need to be added the correct for small changes in angles

What need to do:

- Move derotation from preprocessing to stacking so rotation angle can be updated in a single flow
- Move post processing to separate task/thread to reduce load on stacking thread (since it also need to do rotation)
- Select suitable algorithm that we can run once in several seconds:
    - polar transform + phase correlation
    - registration of several patches 
    - registration of patches around some detected stars?
- Same change will improve performance of post processing since we will can skip some frames if post processing does not handle the load. 


## Improve non-tracking Stacking

Two issues:

- When non-tracking stacking is done exposure times are usually very short, it frequently leads to problems with registration due to lack of suitable signal.

    In order to overcome lack of signal synthetic exposure can be used. For non-tracking case the direction of movement can actually be calculated as we do with derotation, given we know camera orientation, object coordinates in the sky and field of view. Thus we can add images with shift known in advance.

    It would not hold for a long time but probably will be good enough to achieve synthetic exposure of few seconds that would give a signal that is good enough.

- Current derotation assumes that center of FOV is actually the object, in case of non-tracking handling it isn't actually true, the movement is linear and "derotation" is only need to be done when pausing and recentering the object.

## Frame Quality Esimation

Needed for better EAA and Solar-System stacking

- FWHM calculation and estimation to get a base line
- Global brightness calculation (if clouds appear)

Probably requires an additional task pre-stacking.

## Add gradient removal 

It isn't replacement of flats but rather helps to handle light pollution - something like linear (ax+by+c) or quadratic (ax^2+by^2+cxy+dx+ey+f)

## Planetary/Lonar/Solar Stacking

- Need to refactor the code to move post processing to a separate task/thread (same needed for derotation support)
- Likely need to add support of marking registration ROI since doing full scale phase correlation on entire image may be challanging
- Add sharpening post processing control that can work automatically semi automatically (similarly to auto stretch) 