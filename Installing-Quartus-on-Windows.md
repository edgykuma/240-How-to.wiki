# Installing quartus
1. Download [Quartus Prime Lite Edition](https://fpgasoftware.intel.com/20.1/?edition=lite&platform=windows). You will need to create an Intel Account. Clicking the download button will lead you to create an account.

> Select "Quartus Prime (includes Nios II EDS)" and "Cyclone V device support":
>
> (NOTE: This website is kinda wonky, you may need to disable adblock to download)

![](https://i.imgur.com/VsrJiY9.jpg)


2. Un-tar (You may need [7-zip](https://www.7-zip.org/) for this) and install Quartus

![](https://i.imgur.com/d6h2HxQ.png)

3. Install Device Drivers (so that Quartus is compatible with your board):

> Open"Device Installer" in the Windows Search Bar

![](https://i.imgur.com/CL7pa3w.png)

> Keep clicking next until you reach this screen. Then, select the directory containing the downloaded Cyclone V driver files (.qdz):

![](https://i.imgur.com/wAKzfEF.png)

4. Install the USB Drivers (so that Quartus can Program your board):

> Run DPInst.exe, inside your Quartus installation (See directory below):

![](https://i.imgur.com/1Kh15R6.jpg)

> On success, you should see this: 
>
> (NOTE: Certain drivers may fail to install, but we are just looking for the Altera USB-Blaster Device Driver Package)

![](https://i.imgur.com/k19euPM.jpg)

> Alternatively, you can go to the [Terrasic website](http://www.terasic.com.tw/wiki/Altera_USB_Blaster_Driver_Installation_Instructions) to grab the drivers for USB Blaster ii

# Checking that everything works

If everything worked (and your device is powered on and plugged in), you should be able to following steps to see the USB-Blaster option.

![](https://i.imgur.com/Or96SfU.png)
![](https://i.imgur.com/zQ1gJRr.png)
![](https://i.imgur.com/16eIcE1.png)