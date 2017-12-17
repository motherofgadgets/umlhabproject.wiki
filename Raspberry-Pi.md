# Raspberry Pi 


* [Overview](#overview)
* [Using the Raspberry Pi](#using-the-raspberry-pi)
* [Remotely Connecting to the Raspberry Pi](#remotely-connecting-to-the-raspberry-pi)
* [Raspberry Pi Hard Drive Backup/Restore](#raspberry-pi-hard-drive-backup--restore)

## Overview
The main navigation computer for the payload is a Raspberry Pi 2 Model B. Its operating system is the last update of Raspbian Jessie. (The OS will be explained in a later section.) A Raspberry Pi is a small computer and can usually be operated with:
* A micro-USB power cable
* A monitor attached to an HDMI cable
* A USB keyboard
* An ethernet connection
* A USB mouse (optional)

It can be difficult to obtain all the requirements to operate the Raspberry Pi on a regular basis, so we set up a way to remote in to the hard drive from a laptop computer, so that the monitor, keyboard, and mouse are not needed. To learn how to use the remote connection, read the Remoting section.

## Using the Raspberry Pi

There are two ways to operate the Raspberry Pi using a graphical interface. Operating the Raspberry Pi directly requires more peripherals, but is easy to connect. Operating the Raspberry Pi remotely requires less hardware and is more suitable for use in the field, but requires a one-time setup from the computer you will be using to remote connect to the Pi.

Directly operating the Raspberry Pi requires the following:
* Raspberry Pi (included)
* MicroSD card with Raspbian Jessie Operating system (included)
* Micro-USB power cable
* Monitor with HDMI connection or HDMI adapter
* HDMI cable
* USB keyboard
* USB mouse
* Ethernet cable with internet connection (optional)

Connect all peripherals to the Raspberry Pi. As soon as the power is connected, the Raspberry Pi will boot to its desktop. If prompted, the login credentials are:
Login: pi
Password: raspberry


## Remotely Connecting to Raspberry Pi
There are multiple ways to connect to the Raspberry Pi through your laptop. Using VNC is the fastest way I have encountered, and it allows the graphical interface. 

You will need:
* The Raspberry Pi
* Raspberry Pi power supply cable
* A Desktop or Laptop computer
* An Ethernet cable

### 1. Get Raspberry Pi’s IP address
While it is possible to obtain the Pi’s IP address remotely, it is much easier to connect the Pi to an external monitor when you set the remote connection up the first time. Currently, the Raspberry Pi’s Ethernet IP address is configured to be a static 10.42.0.231 . Try using this address to skip the first step, but if that does not work, continue with this step.
**Through Raspberry Pi**
1. On Raspberry Pi, go to Main menu > Preferences > Raspberry Pi Configuration, or enter terminal command raspi-config. Under Interfaces, make sure VNC is enabled
2. Connect the Raspberry Pi via Ethernet to your computer
3. On the Raspberry Pi, open a terminal and enter ifconfig or hostname -I
4. The IP address will likely be listed under eth0.
5. Continue to Step 2.

**For Windows (tested on Windows 10)**
1. Connect the Raspberry Pi via Ethernet to your computer
2. Get your computer’s IP address
1. In the bottom right-hand corner, select your Internet Access
2. Select your current internet connection (not the Ethernet connected to the Raspberry Pi) and select Properties
3. In the new Settings window, scroll down until you find the IPv4 address.
3. Open a command prompt window with Administrator privileges
4. Ping your IP Address, except replace the last set of digits with 255, for example: if your IP address is 192.168.137.1, enter: ping 192.168.137.255
5. Enter command arp -a
6. The IP address for the raspberry pi will appear with a type designation of dynamic.
[[images/ping.PNG]]

### 2. Share your Internet Connection
For Linux
1. Open your Network Connections and edit your ethernet connection.
2. Under the IPv4 Settings Tab, in the drop-down menu labelled Method: select Shared to other computers.

[[images/LinuxWiredConnection.png]]

**For Windows:**
1. Open the Network & Sharing Center
2. Select the new Ethernet connection
3. Select Properties, then the Sharing Tab
4. Check the checkbox next to “Allow other network users to connect through this computer’s Internet connection”

[[images/allow sharing.PNG]]

### 3. VNC Viewer
1. Download VNC Viewer for your OS: https://www.realvnc.com/en/connect/download/viewer/(Do not worry about downloading VNC Connect on the Raspberry Pi, that comes standard with Raspbian.)
2. Run VNC viewer
3. In the search box, enter the Raspberry Pi’s IP address (The first time you connect, you may get a warning that says the server isn’t recognized. This is ok. Click Continue.)
4. When VNC asks you for name and password, enter the Raspberry Pi defaults.


Source:
https://diyhacking.com/connect-raspberry-pi-to-laptop-display/


## Raspberry Pi Hard Drive Backup/Restore 
Occasionally, the hard drive can become corrupted, lost, or damaged, or you may want to move the Raspberry Pi data to another SD drive.

### How to make a backup image
You will need:
* desktop / laptop computer
* microSD card to USB or SD card adapter

**For Windows Users:**
1. Install 7-zip: http://www.7-zip.org/download.html
2. Install Win32 Disk Imager: https://sourceforge.net/projects/win32diskimager/
3. Insert adapter with microSD card
4. Find the letter drive of the microSD card with File Explorer
5. In Disk Imager, click the blue folder icon and select the destination to save your backup image
[[images/sdbackup2_large.png]]
6. To the right of the blue folder, select the letter drive for the microSD card
7. Click the Read Button
8. Use 7-zip to compress image file (using DEFLATE compression)
**For Linux Users:**
1. Insert adapter with microSD card
2. Find the /dev name of the drive (terminal command: lsblk, usually it’s a name like sdb.) If it’s not clear which is the microSD card, try ejecting the SD card, running lsblk, then inserting it again and seeing what changes. The drive has two partitions, so make sure you choose the base name. (Example: choose sdb, not sdb1 or sdb2.)
[[images/lsblk.png]]
3. Enter terminal command:   sudo dd bs=4M if=/dev/<name> status=progress | gzip > <chosen name of img file>.img.gz
(This will take some time. Please be patient.)

**How to upload backup image**
1. Navigate to your Google Drive.
2. In your folder marked Shared With Me, find the Raspberry Pi Backups folder.
3. Click and drag the image file into the folder, or select New and upload it from your hard drive.
NOTE: Even compressed, the image file will be very large—from 2.8 to 3.5 GB—you may wish to use an Ethernet connection rather than Wi-Fi to cut down on upload/download time.

**How to restore a backup image**
For all OS users:
1. Install Etcher: https://etcher.io/
Etcher is an open-source cross-platform application that can burn images to SD and microSD cards. 
2. Insert adapter with microSD card
3. In Etcher, select the img.gz file on your hard drive
4. Select the microSD card to burn to
5. Select Burn. The time the burn will take will be listed below the burn button.
Command Line option for Linux Users:
1. Insert adapter with microSD card
2. Find the /dev name of the drive (use terminal command: lsblk, usually it’s a name like sdb.) If it’s not clear which is the microSD card, try ejecting the SD card, running lsblk, then inserting it again and seeing what changes. The drive has two partitions, so make sure you choose the base name. (Example: choose sdb, not sdb1 or sdb2.)
[[images/lsblk.png]]
3. Enter terminal command:   gunzip --stdout <chosen name of img file>.img.gz | sudo dd bs=4M of=/dev/<name>  status=progress