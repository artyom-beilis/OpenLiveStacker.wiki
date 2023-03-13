# Open Live Stacker UI manual

OpenLiveStacker (OLS) uses web UI for virtually all interaction. It gives an advantage of both remote access the application and portability - something that allows easy implementation of Android support.

## Running the app on Android

Install APK file that can be downloaded from Releases section, you may see some warnings (that it is build for older devices) continue anyway

Open the app. Connect ASI or UVC camera to the device. You may need USB to type-C or to micro-usb adaptor. The device should support OTG and it needs to be enabled under settings. Note, some devices may need external power to USB be provided. For example SVBony's sv105 camera's cable comes with an additional USB power input.

Start the application and on `ASI Device` or `UVC Device` - you'll be asked for permission to access the device and than a browser will be opened with address <http://127.0.0.1:8080>. It is the main OLS interface.

Stacked images and all data is stored under `DCIM/OpenLiveStacker` 

## Running the app on Linux

Build the app (see Readme) and run `./build/ols_cmd driver_name build` where driver_name is either `asi` or `uvc` according to the camera type you are using.

Open browser and access <http://127.0.0.1:8080/> - this is the interface.

1. Provide proper udev rules that provide access to the USB device
2. Run `chmod a+rw /dev/usb/NNN/MMM` where NNN and MMM are device indexes of USB camera, you can find it by running `lsusb -t`
3. Run app as root

## User Interface

### Opening Camera

One the browser is open you are will be suggested to open the camera from the dropdown list once you open it you'll have access to camera configuration and other settings.

![image](https://user-images.githubusercontent.com/14816918/224638159-fb6f6bcc-f836-45e3-bb26-0dd77ff28634.png)

Once the camera is open you need to select the frame format and resolution and start streaming

![image](https://user-images.githubusercontent.com/14816918/224640019-11c156de-2daa-4616-9827-4cce3468e0e8.png)

UVC cameras usually support two formats: `mjpeg` and `yuv2` - mjpeg is JPEG compressed format that gives higher frame-rate while yuv2 is uncompressed format that better preserves original image quality.

ASI cameras support following formats: 

- rgb24 - 8bit format that is converted to RGB at camera level
- raw8 - 8 bit bayer pattern
- mono8 - 8 bit mono image
- raw16 - the full depth 16 bit raw bayer pattern
- mono16 - the full depth 16 bit raw mono image.

It is recommended to use `raw16` or `mono16` format according to camera type to achieve highest dynamic range.

### Full Screen

It is recommended to go to full screen mode in settings for better screen utilization.

![image](https://user-images.githubusercontent.com/14816918/224640365-e058a293-d35d-4d7b-990c-84b74032599c.png)

### Camera Controls

List of available controls will be provided, for example:

![image](https://user-images.githubusercontent.com/14816918/224640552-d07de361-e46a-411a-8acc-4ebcd6ce12d6.png)

In order to change auto parameters like Auto Exposure or Auto While Balance "checkbox" parameter just select/unselect checkbox, to change numerical parameters update the value and press "Enter" to send them to device.

## Stacking

Once video is streaming you have two major configuration controls Camera as described above and live stacking:

![image](https://user-images.githubusercontent.com/14816918/224641996-9cc19a95-64ea-4ed3-aa9c-33aada19b345.png)


