
![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

### Skywire installation guide using the prepared images 

*This guide assumes that you have read and understood the readme.md, downloaded the official images and do every step exactly the way it is described. Misconduct will lead to inability to connect and to potential reflashing. It is very important that there is no IP collision with your existing home router subnet. The default settings of the official images as well as the router of the skyminer are using the 192.168.0.0/24 subnet.*

#### Table of Contents
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Setup ](#setup)
* [Usage](#usage)
* [Troubleshooting](#troubleshooting)

## Introduction
The following guide will describe the necessary steps to install Skywire using the prepared official images on orange pi primes's or other H5 boards.

For stable operation of Skywire, we suggest not deploying Skyminer  to any 
type of public networks, including those in the café, on the campus, in the 
office towers etc.

When Skyminer nodes run for the first time, it takes them a while to finish 
the initialization process. Don’t switch them off in 5 minutes after power on, 
otherwise the Micro SD cards need to be flashed again with the images.

***

## Requirements
* orange pi prime or similar H5 chip board
* etcher.io
* micro sd card adapter + sd card card reader
* laptop/computer with lan port + lan cable

***

## Setup 

First you need to download the [images](https://github.com/skycoin/skywire#ip-presetted-system-images), 
make sure to get all 8 images, each image is prepared to run on a separate orange pi prime.

Unzip the files to .tar files, then unzip them again into folders. 
Unzip one image at a time and rename them to display the node they are representing. By default each images is called ```OrangePiH5_Prime.img``` and you are advised to rename them to ```manager.img```, ```node1.img```,```node2.img``` ,```node3.img``` ,```node4.img``` ,```node5.img``` ,```node6.img``` ,```node7.img``` .

Download [Etcher](https://etcher.io ), it's an image flashing tool from and install it. 
Run Etcher as administrator, then choose the image file in Manager folder and the Micro SD disk connected, and click ‘Flash’.

After flashing successfully, eject the Micro SD and insert it into an Orange Pi 
in Skyminer.

Repeat this procedure until all the 8 images are flashed into 8 different Micro 
SD cards.

***

Once the flashing is done you have two options:
* connect only manager and node1-6 to the skyminer router and use the 8th port for your computer/laptop
* Use the [networking guide](https://github.com/skycoin/skywire/wiki/Networking-guide-for-the-official-router#official-networking-guide-for-the-v1-of-the-official-skyminer) beforehand to prepare the router for access from within your home network

This section will cover the setup choosing option 1, regardless of that you need to make sure you **don't have IP conflicts** as mentioned in the beginning. Your home network needs to be different than *192.168.0.0/24**.
By choosing option 1 you won't be able to view all 8 nodes in the manager, one LAN port of the skyminer router will be used for your computer/laptop to connect to it.

Plugin all previously flashed micro sd cards, connect all orange pi prime to the LAN ports of Skyminer router.

**Make sure that all the switches next to Orange Pi and on the socket are OFF.**

Connect the power cable, then turn on the socket switch, and wait until all the LEDs on the router go off, which indicates the finish of booting, before carrying out the next step.

Then connect Skyminer WAN port to one of the LAN ports of house router, with LEDs lighting up accordingly.
Turn on the switch of the Skywire Manager node, and wait until its LAN status LED lights up on Skyminer router, before carrying out the next step.
After that, turn on the switches of other nodes one by one, with a recommended interval of 15 seconds between booting any two nodes.
When all the 8 LAN LEDs on Skyminer router goes on, all the nodes have booted up successfully. 

Now you can unplug the Ethernet cable of a non-manager node (orange pi prime with images of node1-7) and connect your computer/laptop to the vacant port, in order to manage your nodes in the browser.

***

## Usage

Open a new browser window and type ```192.168.0.2:8000```. The Skywire manager webinterface will appear.
Login via **1234**, you are forced to change it immediately and re-login afterwards.
A successful installation should look like this: 

![manager_7nodes](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/skywire%20installation%20official%20images/manager_7node.jpg)

*Note: keep in mind 1 node is missing due to the fact that your laptop is connected. You are advised to follow the networking guide to fix this. In this example node1 was unplugged from the skyminer router, node0 represents the manager node.*

If you click on the 64-character key of the node, it should look like the following:

![manager_node](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/pubkey_appkey.jpg)

*The red rectangles mark the public key and the app key of the node app of your node.*

For all nodes you should check if you're online by clicking on settings, the discovery address should have a green hook next to it:

![green_hook](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/discovery_green_hook.jpg)

If everything looks good you can label them using this [method](https://github.com/skycoin/skywire/wiki/Networking-guide-for-the-official-router#how-to-obtain-the-ip-address-of-a-node-from-the-webinterface-of-the-manager), to add label to the node list just click on it and start typing.