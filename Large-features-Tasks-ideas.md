# TODO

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
  
## Add support of mount control

Three possible approaches:

1. Port [Indigo](https://www.indigo-astronomy.org/) to Android
    - Pros:
        - it already by design allowed to run as library
        - permissive BSD-2 license (also some 3rd part components are GPL)
    - Cons:
        - Written in C - harder to work 
        - Less common project in comparison to indi
        - non-standard custom made Makefiles
        - For serial protocol works directly with file descriptor (read/write) - so probably at least pipe based simulation is needed to make it work, temios probably possible to "redefine" at header level

2. Port [Indi](https://indilib.org/) to work as library and to Android
    - Pros:
        - Well structured, object oriented C++ design
        - Widely used - with known pitfails - larger community
        - Looks like more mount supported, larger functionality
        - Serial interface is wrapped with `tty_*` functions so easier replacement of USB to serial interface (probably)
    - Cons:
        - Need to replace client/server layer with library interface - not clear if doable at all since all driver designed to run as separate process
        - Very complex infrastructure/dependencies - not clear how to do the separation
3. Implement manually the protocol - at least for synscan, probably lx200 etc
    - Pros:
        - Probably simpler in very short term
    - Cons:
        - I can implement only for Synscan, maybe NexStar since these devices I own
        - Re-implementing existing infrastructure without
        - Still need to use indigo or indi as client for Linux runs
4. Implement SynScan App protocol (not to be confused with synscan telescope)
    - Pros:
        - Even simpler than one above
    - Cons:
        - I can implement only for Synscan
        - Still need to use indigo or indi as client for Linux runs
        - requires running SynScan app on Linux - so solution for Android only

Pitfalls: Android does not provide serial interface, so need to use libusb with appropriate library that converts USB to serial like API. Some implementations use file descriptors directly and it means that middle-ware need to be provided

## Improve non-tracking Stacking

Two issues:

- When non-tracking stacking is done exposure times are usually very short, it frequently leads to problems with registration due to lack of suitable signal.

    In order to overcome lack of signal synthetic exposure can be used. For non-tracking case the direction of movement can actually be calculated as we do with derotation, given we know camera orientation, object coordinates in the sky and field of view. Thus we can add images with shift known in advance.

    It would not hold for a long time but probably will be good enough to achieve synthetic exposure of few seconds that would give a signal that is good enough.

- Current derotation assumes that center of FOV is actually the object, in case of non-tracking handling it isn't actually true, the movement is linear and "derotation" is only need to be done when pausing and recentering the object.


  
## Fix Field Rotation Calculation - Not Sure there is urgency in it

Also OLS calculates field rotation for AZ Mounts it isn't good enough in some cases (probably to various alignment issues)
So registration of rotation need to be added the correct for small changes in angles

What need to do:

- Move derotation from preprocessing to stacking so rotation angle can be updated in a single flow
- Select suitable algorithm that we can run once in several seconds:
    - polar transform + phase correlation
    - registration of several patches 
    - registration of patches around some detected stars?


