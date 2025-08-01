# Creating a development environment for OpenLiveStacker on Windows

1. Open PowerShell and run the command `wsl --install` to install Ubuntu under the Windows Subsystem for Linux.

<img width="1113" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/7c330416-53f0-40f0-af05-6c5d74630e42">

2. Windows will first install the **Windows Subsystem for Linux**.
<img width="1113" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/d7edcbca-7e90-4da6-b021-729fe70680f1">

3. and then the **Ubuntu** Linux distribution.
<img width="1113" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/4730051a-def2-4a13-8455-a78cd3d161e7">

4. Once the installation is complete, you will be asked to reboot your computer.
<img width="1099" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/9539d73f-2467-464b-bdd3-fe47ed3e411a">

5. After the reboot, complete the installation in Powershell by running the command `wsl --install ubuntu`. Note that this window may open automatically after the reboot.

<img width="1112" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/7f1709dd-5b80-4c9c-9e9a-10436b06c97f">

6. Create your user/password in the new Ubuntu distribution.

<img width="1114" alt="image" src="https://github.com/artyom-beilis/OpenLiveStacker/assets/7903045/e77e9be7-bac8-42c2-8229-b0e81315b3bf">
 
Than follow the usual steps for building OpenLiveStacker under Linux.

You can attach USB device to Linux environment using usbip, follow this instructions: https://learn.microsoft.com/en-us/windows/wsl/connect-usb

1. Install usbip-win from official package https://github.com/dorssel/usbipd-win
2. Run as administration `usbipd list` - you'll see devices like

    ```
    5-3    03c3:224a  ZWO ASI224MC Camera        
    ```
3. Bind it `usbipd bind --busid 5-3`
4. Attach to wsl `usbipd attach --wsl --busid 5-3`
5. Now in Ubuntu in WSL you can run lsubs
    
    ```
    $ lsusb
    Bus 001 Device 004: ID 03c3:224a ZWO ASI224MC
    ```
6. You may need to change permissions of the device to access it  `sudo chmod 666 /dev/bus/usb/001/004` - note Bus and Device ids in lsusb output
