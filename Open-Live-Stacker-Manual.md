# Open Live Stacker  Manual

OpenLiveStacker is an application for Electronically Assisted Astronomy (EAA) that uses external camera for imaging and Live Stacking. It runs in Android and in Linux environment.

## Starting

### Installing the OLS on Android

Install APK file that can be downloaded from [Releases section](https://github.com/artyom-beilis/OpenLiveStacker/releases)

![image](https://user-images.githubusercontent.com/14816918/224715777-a1a70cf3-7df2-46db-a0a1-36593e596ee6.png)

### Starting OLS

Open the application, you'll be asked for Geolocation that is useful for various astronomical computations.

Connect the camera to the device. You may need USB to type-C or to micro-usb adaptor. The Android device should support OTG and it needs to be enabled under settings. Note, some devices may need external power to USB be provided. For example SVBony's sv105 camera's cable comes with an additional USB power input.

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/9aff8a6e-24be-43f9-afcb-b11c66ed6508)

There are following items on the screen:

- Start application using USB Video Class (UVC) Driver - standard protocol used for web-cameras and cameras like SVBony sv105.
- Start application using ASI ZWO camera driver 
- Start application using ToupTek camera driver 
- Start application using simulation video of M44 captured with telescope with 400mm focal length and 3.75um pixel size very useful for testing an demonstration
- Option: use internal phone storage or externally mounted SD card
- Option: use UI in landscape more regardless of the device orientation
- Option: open the UI in external browser rather than internal webview
- Information about the location of the saved data

Start the application and on `ASI Device`, `ToupTek` Device or `UVC Device` - you'll be asked for permission to access the device and Camera (it required on some devices) and than a main UI will be opened.

All the data is saved under `Android/media/org.openlivestacker/files/OpenLiveStacker` 

Note: OpenLiveStacker uses web interface to show all controls. You can check "Use External Browser", a browser with and address <http://127.0.0.1:8080> will be opened instead. It is the main OLS interface. 

Here a screenshot of live stacking session:

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/4ca7318e-4e21-487f-9039-7ff417602e5e)

To finish you just press back button on Android screen and then press "Close and Exit"

You can always return to main UI by pressing Live View

## Camera Controls

One the main UI is open you are will be suggested to open the camera from the dropdown list once you open it you'll have access to camera configuration and other settings.

![image](https://user-images.githubusercontent.com/14816918/224638159-fb6f6bcc-f836-45e3-bb26-0dd77ff28634.png)

Once the camera is open you can configure the camera:

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/06a6c5bc-7abf-4b0a-941f-5b2829474619)

Now you can configure camera settings, select stream format and start video stream by pressing stream

### Stream format

It consists of data format, resolution and optional binning

First is data format

- UVC cameras usually support two formats: `mjpeg` and `yuv2` - mjpeg is JPEG compressed format that gives higher frame-rate while yuv2 is uncompressed format that better preserves original image quality and it is recommended to use for stacking.
- ASI cameras support following formats: 
    - raw16 - the full depth 16 bit raw bayer pattern
    - mono16 - the full depth 16 bit raw mono image.
    - rgb24 - 8bit format that is converted to RGB at camera level
    - raw8 - 8 bit bayer pattern
    - mono8 - 8 bit mono image
- ToupTek support raw16, mono16 and rgb24

    It is recommended to use `raw16` or `mono16` format according to camera type to achieve highest dynamic range.

Next is resolution for example 1920x1080 - note, for UVC cameras smaller resolution means downscaling, for ASI and Toup it is smaller ROI marked with what part of roi is given. And finally binning for example bin2- for cameras that support binning, for example

- mjpeg:1920x1080 - full frame for SVBony sv105, mjpeg
- yuv2:640x480 - downscale frame for SVBony sv105, non-compressed data
- raw16:1304x976 - full frame for for ASI224MC
- raw16:652x488:roi=1/2 - small ROI for ASI224MC
- raw16:652x488:bin2 - full frame for ASI224MC with x2 binning

### Camera Settings

There two to common configurations for all cameras:

1. FPS limit - the maximal frame rate for the app. Note, some cameras can reach 100 and 200 frames per second. Such loads isn't something handheld device can deal with it. Thus FPS limit is defined to prevent too much processing load on the device
2. "Auto Str." - auto stretch control that does automatic stretching of live images. It is applied as post processing for live stream and does not affect stacking.

There is a further list of available controls specific to camera.

![image](https://user-images.githubusercontent.com/14816918/224640552-d07de361-e46a-411a-8acc-4ebcd6ce12d6.png)

In order to change auto parameters like Auto Exposure or Auto While Balance "checkbox" parameter just select/unselect checkbox, to change numerical parameters update the value and press "Enter" or "set" to send them to device.

Some parameters like temperature are "read-only"

### Camera Profiles

Once you configured your camera and your dark frames as desired you can save the configuration profile by opening Settings -> Profiles -> New

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/ca5a6b94-cd63-4313-a9c6-bdc17f4478e3)

After that you can select one of the saved profiles and quickly switch between various camera/darks configurations

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/b826b641-e001-455e-ad5d-e47c0d6dc4bc)

This allows you both restore camera configuration your need and switch quickly between profiles for different object types or senarios

## Stacking

Once video is streaming you have following controls are available

![image](https://user-images.githubusercontent.com/14816918/230980824-f248a811-6c38-4968-ad51-080841a6271f.png)

- Camera and application settings
- Stacking controls and settings
- Plate solving

### Stacking Configuration

Once you open stacking menu you'll see two methods: Deep Space Object and Calibration

![image](https://user-images.githubusercontent.com/14816918/224694553-3f877599-52ca-45f6-9f9c-b13a757502f8.png)

There are two common options for both methods:

- "Save All Frames" - save all input images so you can do processing with offline tools
- "Delay" - set a delay for start stacking operation - in case your phone is placed on the telescope itself - wait for shaking to stop.

Once you configured your stacking settings - press "Stack" button to go to Live stacking mode

### Calibration Frames Stacking

When you prepare your calibration frames you need to provide a name and just stack them. Note in the name what is the calibration frame is and what are general parameters, for example `darks_2s_gain200` - so you know when and how to use it

![image](https://user-images.githubusercontent.com/14816918/224694852-c52a83ec-90b7-4256-ae78-d0879b5ed607.png)

OLS supports following types of frames right now: darks (should have same exposure, gain and other _camera_ settings), flats - calibration of image non-uniformity and dark-flats - same configuration as flats but with closed lid.

- Darks - correct the background noise of sensor at given configuration  (hot pixels, pattern noise, amp glow etc) it is done with same exposure, gaib as other parameters that you are going to capture images with. It is temperature sensitive - so for cooled cameras make sure you use target temperature. For non-cooled cameras you may need to re calibrate when environment changes. You capture them with camera lid on the objective or even just with camera with closed dust cap. It is additive correction.
- Flats - corrects for optical path imperfections like vignetting, dust shadows. It is multiplicative component. It depends on optical configuration. You collect it by using quite short exposure - cover the objective with some diffusing material or put a bright screen over the objective as described below. When you capture make sure you obtain non-saturated image somewhat dark gray image. It is multiplication correction. And it depends on your optical configuration. Even rotating camera may require re-calibration.
- Dark flats - is darks for Flats correction - to remove offsets from flats - taken with same conditions as flats (exposure/gain) but with camera lid on.

How correction works:

    corrected_flats = flats - dark_flats
    correcting_factor  = max(corrected_flats) / corrected_flats
    corrected_image = max(image - darks,0) * correcting_factor

### Flats calibration using tablet's/smartphone'e screen

In order to calibrate flats you usually need uniform surface of light and tablet's screen can be one. So you can use the tablet's or the phone's screen you are running OLS on as such a flat surface.

- Set Delay for a few seconds - that you can sure you can put the screen on the top of the telescope objective
- Set white screen for the number of seconds you want to collect flats for.

When you press "Star" the screen will turn white and you can put it quickly in front of the scope. After "Delay" seconds the collection will start and will pause automatically after "white screen seconds" - there will be more Delay seconds white screen. It would return to normal after that when stacking is paused and flat image can be seen and recaptured if needed.

So for example if you set Delay for 5 seconds and white screen for 3 seconds than overall you have 5+3+5 seconds of white screen of which 3 second of data will be collected.

All you need is to press save after completion

### Deep Space Objects Stacking

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/b64512a0-1614-4f03-8d7a-72cbec72a080)

Lets go over parameters:

#### General:

*Object Id* - the code of the object like M31 or NGC457. It also sets the RA/DE coordinates of the object. It is very important for Alt-Az stacking, optional.

*Extra Name* - name prefix that is given to an object you are stacking, not mandatory but helps identifying an object you are stacking. Note if you specify Object ID you can skip on it since object id is added to the name as well

#### Field Rotation Compensation Settings.

If you are using alt-az mount you'll need to handle field rotation. OLS uses very fast and efficient Fast Furrier Transform registration algorithms. However provides only shift information and does not measure rotation. However field rotation is something that can easily and accurately can can be calculated. And as a good rule, if you know something in advance - use it.

So in order to enable rotation compensation on Alt-AZ mounts:

- Select the "_Derotate_" checkbox
- If you are using Newtonian scope or mirror diagonal that mirrors the image - select "_Derotate Mirror_" - since such optical setup actually changes the direction of the rotation
- Object Id or known RA/DE coordinates must be provided
- Geolocation Lat/Lon should be provided. If not configured automatically under Settings - Generarl you can always enter them manually there.

#### Calibration Frames:

Darks, Flats and Dark Flats - you can select ones that you prepared before from the drop down list. Note: to use dark flats you need to specify flats for obvious reason.

#### Misk

- Remove Satellites - remove satellite trails - basically it removes brightest pixel from the stack, so if for example use collected 10 frames only 9 out of 10 data points per pixels are used for an average and maximal is thrown away
- Save All Frames - saves all input light frames in stack under `debug` directory so they can be used either for debugging or offline post processing.
- Delay (s) - set a delay of N seconds. It is useful when the smartphone or tablet are connected directly to the scope or mount. This activates the delay of N seconds before stack stars, additionally when pause is pressed last frame is discarded to prevent motion blur entering the stack.


## Live Stacking Controls

### General Controls

There are several live stacking controls:

Top Left corner:

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/f950ce14-625f-4e87-87bc-5c67025012ae)

- Settings - general settings
- Plate Solving - run plate solving on stacked image
- Pause/Resume - pause and resume stacking - useful for non-tracking mount where you correct the position and restart stacking, or pause stacking and review it without adding more images
- Stop stacking and return to live view. Note: if there are more than 60s of stacked data that hadn't been saved you'll be prompted to confirm stopping.
- Save result, each time you press save a new version is saved

    Note: there are two images are saved
    
    - `stacked/stacking_id_stacked_vN.jpeg` - the image as you see. N is the version
    - `stacked/stacking_id_stacked_vN.tiff` - stacked 16 bit tiff but without white balance and stretch - for offline post-processing. 
- Stretch configuration that handles manual/auto stretch

Top right corner:

![image](https://user-images.githubusercontent.com/14816918/224707585-84b99e33-8d7f-40df-a55d-304d28cf55f7.png)

It is live video preview. It opens a 4 times downscaled live image in top right corner - it is useful when manual tracking is used to see the actual position camera looks at, or to see any anomalies during stacking session.

Bottom right

![image](https://user-images.githubusercontent.com/14816918/224710552-e7c4e128-10c3-486b-9113-8ca4c502cbde.png)

Statistics is shown as following: Stacked Images / Failed due to registration / Skipped due to overload.

- Failure due to registration may occur of the frame drifted too far or too fast in comparison to previous frames
- If the framerate is high, there may be frames skipped due to overload - the app can't handle the stacking fast enough so frames are dropped

### Stretch Controls

By default OLS does auto-stretching, however sometimes using manual controls you can get better results. 

There are 3 stretch controls

![image](https://user-images.githubusercontent.com/14816918/224712175-f9475730-fc04-4717-a2a7-99a11a555de9.png)

- `L` - cut low - remove low potion of the range (usually due to light pollution or background noise) range [0-1]
- `H` - cut high or digital gain  - stretch the image by multiplying it by factor or cutting high area. range [1-16]
- `γ` - gamma - gamma correction - range [1..8]

When "Auto" is selected these values are defined automatically, when switching to manual mode, these values would be the ones that auto-stretching have calculated before.

## Plate Solving

OpenLiveStacker provides integration with [ASTAP plate solver](https://www.hnsky.org/astap.htm) that can help navigating when the goto or manual mount aren't accurate enough to bring the expected target directly to camera field of view.

### Setting up plate solver on Linux

Install/download `astap_cli` (or normal `astap`) and download one of the recommended databases:

- D50 - for: 10 > fov > 0.2 degrees, around 900MB
- D20 - for: 10 > fov > 0.3 degrees, around 400MB
- D05 - for: 10 > fov > 0.6 degrees, around 100MB
- G05 - for: 20 > fov > 1.0 degrees, around 100MB
- W08 - for: fov > 20 degrees, around 0.3MB


That make sure that your `config.json` includes `exe` path to `astap_cli` or to `astap` and `db` points to unpacked database location. If you use ordinary installation of ASTAP that has standard db location you can keep exe as just `astap` or `astap_cli` without full path.

Here example

```
{
    "libdir" : "./build",
    "driver" : "asi",
    "astap" : {
        "exe": "/usr/local/bin/astap_cli", 
        "db": "/opt/astap"
    }
}
```

It is also possible to download ASTAP database from configuration menu

### Setting up plate solver on Andoid

Also open live stacker APK contains `astap_cli`, it does not contain the database itself. You need to download the plate solving database on your device to make it useful.

Go to configuration menu and press on `ASTAP` button. Select a suitable database and click download. It can take some time depending on your communication speed.

Note, for Android 11 users and above. You can't download the database outside the app due to permission model on the newer devices.

### Using plate solver

In order to use plate solver you need to point the telescope to the close direction of the target you are looking for. Since most of tools aren't perfect there is high chance that you may be little bit off. It also may be the case that you don't even know if you are pointing to correct location since the object is very dim and is invisible in non-stacked frames.

Once the telescope is pointing to a location in close proximity to the target open Plate Solving menu and configure it.

- Vertical field of view in degrees. It can be either inserted manually or automatically from pixel size and focal length (updating last to modifies FOV value)
- RA and DEC coordinates of object. You can also enter object identification and if it is present in the database RA and DE will be filled automatically.
- Search radius in degrees around the target

![image](https://user-images.githubusercontent.com/14816918/230987070-68ca88d5-86d3-4ca9-a4be-cae7bd29be51.png)


Once you press on `Solve` button astap started and if it succeeds an image with an arrow pointing to the target (maybe outside FOV) and the distance to target in degrees and correction that need to be done in either Alt/Az mode or polar RA/DE

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/736b6c63-739d-459e-8cab-5408d86b3473)

If solving fails a error message will be shown. You can press "Restart" button and try solving again after adjusting.

## Saved data

The data is saved into data directory and on Android to `Android/media/org.openlivestacker/files/OpenLiveStacker`. It contains following 

- stacked - list of stacked results, jpeg after stretching and 16bit tiff before stretching and white balance.

    For example:

        data/stacked/Orion_Nebula_m42_20230313_140554_stacked.jpeg
        data/stacked/Orion_Nebula_m42_20230313_140554_stacked.tiff

    Where first part is object name if given, catalogue id if provided, and finally the collection date and time.

- calibration - data of calibration frames - floating point tiff files and their index for application
- debug - raw frames collected during stacking, either jpeg or tiffs 
- db - ASTAP database

If "Use External SD Card" is checked an SD card is going to be used to store all the data.


## Images

Developer's RIG - AZ GTi, 60mm archomat, ASI ZWO 224MC and Android Tablet

![rig](https://user-images.githubusercontent.com/14816918/229337011-72031279-8de8-4be0-b1a1-61d592525230.jpeg)






