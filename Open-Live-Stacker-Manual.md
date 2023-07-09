# Open Live Stacker  Manual

OpenLiveStacker runs on both Android and regular Linux environment.

OpenLiveStacker (OLS) uses web UI for virtually all interaction. It gives an advantage of both remote access the application and portability - something that allows easy implementation of Android support.

## Running the app on Android

Install APK file that can be downloaded from [Releases section](https://github.com/artyom-beilis/OpenLiveStacker/releases), you may see some warnings (that it is build for older devices) continue anyway.

![image](https://user-images.githubusercontent.com/14816918/224715777-a1a70cf3-7df2-46db-a0a1-36593e596ee6.png)

Open the app, you'll be asked for Geolocation. It is used for astronomical calculations for derotation support and corrections after plate solving. If you don't provide it you can always enter the values manually

Connect ASI or UVC camera to the device. You may need USB to type-C or to micro-usb adaptor. The device should support OTG and it needs to be enabled under settings. Note, some devices may need external power to USB be provided. For example SVBony's sv105 camera's cable comes with an additional USB power input.

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/9016a973-de98-46d8-b441-c3018d3c0b46)


There are following items on the screen:

- Start application using ASI ZWO camera driver 
- Start application using USB Video Class (UVC) Driver - standard protocol used for web-cameras and cameras like SVBony sv105.
- Start application using simulation video of M44 captured with telescope with 400mm focal length and 3.75um pixel size very useful for testing an demonstration
- Option: use internal phone storage or externally mounted SD card
- Option: open the UI in external browser rather than internal webview
- Information about the location of the saved data


Start the application and on `ASI Device` or `UVC Device` - you'll be asked for permission to access the device and than a live view will be opened and new activity. If you check "Use External Browser", a browser with and address <http://127.0.0.1:8080> will be opened instead. It is the main OLS interface. There is also "Simulated Device" that is used for development and testing purposes.

Stacked images and all data is stored under `Android/media/org.openlivestacker/files/OpenLiveStacker` 

Here a screenshot of live stacking session:

![image](https://user-images.githubusercontent.com/14816918/224716777-cc5d522c-dca3-41ed-9229-5556f3ddb6f1.png)

## Running the app on Linux

Build the app (see Readme) and run `./build/ols_cmd config.js`.

The `config.js` contains following fields:

- `libdir` - path to directory with drivers, in our case `build`
- `driver` - the name of the driver to be used: either `asi` or `uvc` according to the camera type you are using, or alternatively you can use `wdir` - watch directory driver for generic camera assuming camera can save images into directory as "live-stream"
- `astap` - configuration of ASTAP plate solver

Open browser and access <http://127.0.0.1:8080/> - this is the interface.

1. Provide proper udev rules that provide access to the USB device
2. Run `chmod a+rw /dev/usb/NNN/MMM` where NNN and MMM are device indexes of USB camera, you can find it by running `lsusb -t`
3. Run app as root

### Using watch directory driver

It is for integration with Indi, Raspberry PI, DSLR and other cameras that can save in real time images into directory. You need to build it with libraw support to handle raw or dng files.

In this case you use `wdir` driver and configure it with following parameters:

- `width` and `height` - image size
- `format` - image format - can be `rgb48` for raw images or other 16 bit images (tiff, 16 bit png), `rgb8` for 8 bit images (like jpeg)
- `path` - the path to directory to watch

For example `config.js`

```
{
    "libdir" : "./build",
    "driver" : "wdir",
    "wdir" : {
        "width" : 2028,
        "height": 1520,
        "format" : "rgb48",
        "path" : "./wd"
    }
}
```

**WARNING**: once it runs any image or file that is copied to the directory will be processed and removed!

## User Interface

### Opening Camera

One the browser is open you are will be suggested to open the camera from the dropdown list once you open it you'll have access to camera configuration and other settings.

![image](https://user-images.githubusercontent.com/14816918/224638159-fb6f6bcc-f836-45e3-bb26-0dd77ff28634.png)

Once the camera is open you need to select the frame format and resolution and start streaming

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/1d8a7119-c644-4a43-b932-11aafaf0de1b)

UVC cameras usually support two formats: `mjpeg` and `yuv2` - mjpeg is JPEG compressed format that gives higher frame-rate while yuv2 is uncompressed format that better preserves original image quality.

ASI cameras support following formats: 

- rgb24 - 8bit format that is converted to RGB at camera level
- raw8 - 8 bit bayer pattern
- mono8 - 8 bit mono image
- raw16 - the full depth 16 bit raw bayer pattern
- mono16 - the full depth 16 bit raw mono image.

It is recommended to use `raw16` or `mono16` format according to camera type to achieve highest dynamic range.

### Full Screen

It is recommended to go to full screen mode in settings for better screen utilization when working on Linux or external broweser.

![image](https://user-images.githubusercontent.com/14816918/224640365-e058a293-d35d-4d7b-990c-84b74032599c.png)

### Camera Controls

List of available controls will be provided, for example:

![image](https://user-images.githubusercontent.com/14816918/224640552-d07de361-e46a-411a-8acc-4ebcd6ce12d6.png)

In order to change auto parameters like Auto Exposure or Auto While Balance "checkbox" parameter just select/unselect checkbox, to change numerical parameters update the value and press "Enter" or "set" to send them to device.

Note, there is special "Auto Str." - auto stretch control that does automatic stretching of live images - it is applied as post processing and does not affect stacking.

### Camera Profiles

Once you configured your camera and your dark frames as desired you can save the configuration profile by opening Settings -> Profiles -> New

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/ca5a6b94-cd63-4313-a9c6-bdc17f4478e3)

After that you can select one of the saved profiles and quickly switch between various camera/darks configurations

![image](https://github.com/artyom-beilis/OpenLiveStacker/assets/14816918/b826b641-e001-455e-ad5d-e47c0d6dc4bc)


## General Controls

Once video is streaming you have following controls are available

![image](https://user-images.githubusercontent.com/14816918/230980824-f248a811-6c38-4968-ad51-080841a6271f.png)

- Camera and application settings
- Stacking controls and settings
- Plate solving

## Stacking Configuration

Once you open stacking menu you'll see two methods: Deep Space Object and Calibration

![image](https://user-images.githubusercontent.com/14816918/224694553-3f877599-52ca-45f6-9f9c-b13a757502f8.png)

Note you can select "Debug" checkbox to save intermediate frames for post-processing offline. mjpeg stream images are saved as jpeg files and the rest as RGB tiff files in 8 or 16 bit according to the camera setup. Be careful they can take lot of disk space so use with care.

Once you configured your stacking settings - press "Stack" button to go to Live stacking mode

### Calibration Frames Stacking

When you prepare your calibration frames you need to provide a name and just stack them. Note in the name what is the calibration frame is and what are general parameters, for example `darks_2s_gain200` - so you know when and how to use it

![image](https://user-images.githubusercontent.com/14816918/224694852-c52a83ec-90b7-4256-ae78-d0879b5ed607.png)

OLS supports following types of frames right now: darks (should have same exposure, gain and other _camera_ settings), flats - calibration of image non-uniformity and dark flats - same configuration as flats but with closed lid.

After configuring press "Stack" to move to stacking mode.

### Deep Space Objects Stacking

![image](https://user-images.githubusercontent.com/14816918/224697631-2f6536c7-fdf1-4d9d-a98a-f3d7ca0d5381.png)

Lets go over parameters:

#### General:

*Object Name* - the name prefix that is given to an object you are stacking, not mandatory but helps identifying an object you are stacking. Note if you specify Object ID you can skip on it since object id is added to the name as well

#### Calibration Frames:

Darks, Flats and Dark Flats - you can select ones that you prepared before from the drop down list. Note: to use dark flats you need to specify flats for obvious reason.

#### Field Rotation Compensation Settings.

If you are using alt-az mount you'll need to handle field rotation. OLS uses very fast and efficient Fast Furrier Transform registration algorithms. However provides only shift information and does not measure rotation. However field rotation is something that can easily and accurately can can be calculated. And as a good rule, if you know something in advance - use it.

In order to calculate accurate field rotation you need to know:

- Current time - so make sure the time and time zone are setup correctly
- Geolocation - latitude and longitude - they are detected automatically by browser if such information is available 
- RA/DE coordinates of the object - that can be derived from object id

So in order to enable rotation compensation:

- Select the "_Derotate_" checkbox
- If you are using Newtonian scope or mirror diagonal that mirrors the image - select "_Derotate Mirror_" - since such optical setup actually changes the direction of the rotation
- Enter the "_Object ID_", for example m42, ngc472, ic434. It would automatically fill the Target's RA and DE.
- Geolocation Lat/Lon should be filled automatically if supported by browser. You can always enter them manually

## Live Stacking Controls

### General Controls

There are several live stacking controls:

Top Left corner:

![image](https://user-images.githubusercontent.com/14816918/233453016-6c1971ee-2e7a-42e7-b186-e2b6087c7ba6.png)

- Plate Solving - run plate solving on stacked image
- Pause/Resume - pause and resume stacking - useful for non-tracking mount where you correct the position and restart stacking, or pause stacking and review it without adding more images
- Save and Finish stacking and save the result.

    Note: there are two images are saved
    
    - `stacked/stacking_id_stacked.jpeg` - the image as you see. 
    - `stacked/stacking_id_stacked.tiff` - stacked 16 bit tiff but without white balance and stretch - for offline post-processing. 
- Discard and Finish - discard stacked image and return back to live video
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






