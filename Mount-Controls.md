# Experimental Mount Controls

OpenLiveStacker mount control is based on indi.

## Connecting to the mount

In order to connect to mount go to Mount tab in settings

1.  Select driver you want to use

    ![image](https://github.com/user-attachments/assets/56b5e254-d0a7-456b-9337-5f1b44d2029f)

    Note you can also connect to remote indi server by using `indi:remote` driver name
2.  Select communication settings and host/port, and press connect. Note on Android only network (wifi) mount controls
    are supported, in Linux and remote indi server serial connection is supported as well

    ![image](https://github.com/user-attachments/assets/c0228cfb-562e-4ede-86a4-0dec83402722)
3.  You now see a general settings tab with information and various options for mount
    
    ![image](https://github.com/user-attachments/assets/1d90440f-ba27-4e8f-a8c3-4938d3109bef)

    Some of the options: 
    
    - Tracking speed
    - Min/Max altitude limits - they are enforced strictly on goto, but during manual slew or slew to the target, the mount may slightly pass these limits - so use with care 
    - Geolocation and pointing information
    - Alignment information. When mount support alignment via INDI number of alignment points is shown. You can reset the alignment by pressing "Reset" button. Alignment is preserved between application starts. So if you shut down the mount and restarted it, it is good idea to reset the alignment.
    - "Sun" goto support - it is disable by default for safety reasons. Enable only with proper solar equipment

## General controls

Once the mount is connected the mount controls button will appear 
![image](https://github.com/user-attachments/assets/ba56eae1-d2f6-4184-92a2-f2dfe7334ccb)

Upon pressing mount controls appear on the screen:

![image](https://github.com/user-attachments/assets/cd88c793-b094-4c9a-9e09-806fe73b00bc)
