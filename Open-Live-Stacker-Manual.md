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
