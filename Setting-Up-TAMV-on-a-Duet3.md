## Useful Links

1. [Set up headless Raspberry Pi VNC](https://scruss.com/blog/2017/06/12/headless-raspberry-pi-vnc-useful-resolution/)
2. [VNC Viewer for Windows (freeware)](https://www.realvnc.com/en/connect/download/viewer/)
3. [PuTTY SSH client for Windows (freeware)](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

# Installation steps:
1. [Enable boot to desktop and VNC for your Raspberry Pi](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#1-enable-boot-to-desktop-and-vnc-for-your-raspberry-pi)
2. [Connect to the Raspberry Pi using VNC Viewer on Windows](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#2-connect-to-the-raspberry-pi-using-vnc-viewer-on-windows)
3. [Install the OpenCV libraries and dependencies](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#3-install-the-opencv-libraries-and-dependencies)
4. [Install the DuetWebAPI library](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#4-install-the-duetwebapi-library)
5. [Install the TAMV library](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#5-install-the-tamv-library)
6. [Modify Python path variables to access DuetWebAPI from TAMV](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#6-modify-python-path-variables-to-access-duetwebapi-from-tamv)
7. [_(pending) Webcam mounting and TAMV preparation_](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#7-pending-webcam-mounting-and-tamv-preparation)
8. [_(pending) Running TAMV calibration for the first time_](https://github.com/machineagency/jubilee/wiki/Setting-Up-TAMV-on-a-Duet3#8-pending-running-tamv-calibration-for-the-first-time)

## What you'll need before you start
1. A Raspberry Pi with a working installation of Raspbian, with an internet connection from the Pi
2. Your SUDO user of choice (default is usually the "pi" user) and SUDO password (default is "raspberry") with SSH login
3. An SSH client of your choosing
4. A VNC client of your choosing

## 1. Enable boot to desktop and VNC for your Raspberry Pi
1.1.Login via _SSH_ to your Raspberry Pi and and run the Raspberry Pi config tool using the command:
 
```sudo raspi-config```

![Running raspi-config](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/01.PNG)

1.2. Select "3 Boot Options"
![Boot Options](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/02.PNG)

1.3. Select "Desktop / CLI"
![Desktop/CLI](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/03.PNG)

1.4. Select "Desktop"
![Selecting desktop mode](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/04.PNG)

1.5. Now from the main menu, select "5 Interfacing Options"
![Interfacing options](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/05.PNG)

1.6. Select "VNC"
![VNC](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/06.PNG)

1.7. Confirm that you would like to _enable_ VNC server by selecting "Yes"
![Confirm VNC](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/07.PNG)

1.8. You'll get a confirmation that the VNC server has been enabled
![VNC enabled confirmation](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/00-pi-setup/08.PNG)

1.9. Select the "7 Advanced Options" from the main menu

1.10. Select "Resolution"

1.11. Select "DMT Mode 16 1024x768" or any other resolution you'd like

1.12. Once you're done, reboot the Raspberry Pi!

## 2. Connect to the Raspberry Pi using VNC Viewer on Windows
2.1. Launch VNC Viewer on your computer, and select "File" -> "New connection..."
![New connection](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/01-VNC-setup/01.PNG)

2.2 Enter the IP address or network name of your Raspberry Pi in the "VNC Server" field, and give this connection a name to identify it in the VNC viewer connection list
![Server details](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/01-VNC-setup/02.PNG)

2.3. Right-click on the new connection you've just created and select "Connect"
![Connect](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/01-VNC-setup/03.PNG)

2.4. You'll be connected to your Raspberry Pi and prompted for a username and password. Use your SUDO login credentials (most commonly the Pi user) and click "Log In"
![Login to Pi](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/01-VNC-setup/04.PNG)

2.5. Welcome to the Raspbian desktop! Your background and interface may vary depending on the version of Raspbian you have running on the Pi
![Raspbian desktop](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/01-VNC-setup/05.PNG)

## 3. Install the OpenCV libraries and dependencies
3.1. Launch a new "Terminal" process to access the CLI (Command Line Interface) of your Pi
![Terminal window](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/02-opencv-install/01.PNG)

_*****NOTE: The terminal will launch into your "home" directory, which is "/home/_username_" under Linux. The following screenshots were for a user called "tamv", but generally you'll be seeing the "pi" user_

3.2. Run the following command from the prompt, which will clone the GitHub repo from Danal to the current folder you're in:

```git clone https://github.com/DanalEstes/installOpenCV.git```

![git clone scripts](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/02-opencv-install/02.PNG)

3.3. Once the clone is done, you'll need to switch to the new folder using: ```cd installOpenCV``` and then run the installation script using: 

```./installOpenCV.sh```

You'll get a welcoming message from Danal, and the script will prompt you for a sudo password to start installing any updates, dependencies, and upgrades needed to get OpenCV on your machine. Be warned that this process should take anywhere from 45 minutes to an hour to complete, and make sure your Pi doesn't run out of power during this period, especially if you're running it off a battery source.

![Run installation script](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/02-opencv-install/04.PNG)

3.4. Go grab a coffee/tea/beer/nap until the process is done. It should complete without any warnings since Danal did a great job of setting this up for everyone!

3.5. Once the process has been completed, do a little victory dance if you'd like.

## 4. Install the DuetWebAPI library
4.1. Launch a terminal window into your home directory (if you don't already have one open from the last step). Make sure you're actually in the home location "/home/_username_" e.g. ```cd/home/pi```

4.2. Run the following command to clone the repo to the local folder:

```git clone https://github.com/DanalEstes/DuetWebAPI.git```
![Cloning repo](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/03-DuetWebAPI/01.PNG)

## 5. Install the TAMV library
5.1. Launch a terminal window into your home directory (if you don't already have one open from the last step). Make sure you're actually in the home location "/home/_username_" e.g. ```cd/home/pi```

5.2. Run the following command to clone the repo to the local folder:

```git clone https://github.com/DanalEstes/TAMV.git```
![Cloning repo](https://github.com/HaythamB/TAMV/blob/H2B/installation-guide/04-TAMV/01.PNG)


## 6. Modify Python path variables to access DuetWebAPI from TAMV
## 7. _(pending) Webcam mounting and TAMV preparation_
## 8. _(pending) Running TAMV calibration for the first time_