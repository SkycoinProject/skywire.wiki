
![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

## Skywire Manager Web Interface User Guide

<div align="center"><em>This guide assumes that you have read and understood the readme.md and installed Skywire correctly. It also assumes that the Skywire manager and the respective secondary Skywire nodes are operating within the 192.168.0.0/24 subnet as well as that the manager is assigned the IP address 192.168.0.2.</em></div>

#### Table of Contents
* [Introduction](#introduction)
* [Usage](#usage)
   - [User Interface V1](#user-interface-v1)
   - [User Interface V2](#user-interface-v2)

## Introduction
The Skywire software provides a user interface (UI) to enable simple management of the deployed Skywire nodes. This article explains the currently available web interfaces 

Please note that user interface V1 is outdated and only available by either reverting the software to a previous version or by using the prepared images. You are highly encouraged to update your software to use the latest version thus providing you the latest user interface V2. Please refer to the ['next steps' subsection in the installation guide](https://github.com/SkycoinProject/skywire/wiki/Skyminer-Skywire-Installation-Guide#prepared-images) how to update your software if you used the prepared images. 

***

## Usage
This section covers the currenlty available manager web interfaces and their usage.

### User Interface V1
Open a new browser tab and visit ```192.168.0.2:8000```. The Skywire manager web interface will appear:

![manager_login](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/manager_login.png)

Login with the password **1234**, you are forced to change it immediately and re-login afterward.
A successful installation should look like this: 

![manager_7nodes](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/skywire%20installation%20official%20images/manager_7node.jpg)

*Note: keep in mind 1 node is missing due to the fact that your laptop is connected. You are advised to follow the networking guide to fix this. In this example node1 was unplugged from the Skyminer router, node0 represents the manager node.*

If you click on the 64-character key of the node, it should look like the following:

![manager_node](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/networking_guide_pictures/pubkey_appkey.jpg)

*The red rectangles mark the public key and the app key of the node app of your node.*

You should verify for all nodes that they are connected to the correct discovery server. By clicking on settings you should look at this screen with a green checkmark next to it.

![green_hook_new](https://raw.githubusercontent.com/asxtree/skywire/patch-1/binary_data_storage/pictures/Verify_connected/discovery_green_hook_new.png)

Additional to that you should look for your keys on the [discovery website](http://testnet.skywire.skycoin.com:8001/) to be sure that your uptime is being counted. Check out [this guide](https://github.com/SkycoinProject/skywire/wiki/Online-Status-Verification-User-Guide) to get further instructions on how to stay online.


If everything looks good you can label them by their IP addresses using this [method](https://github.com/SkycoinProject/skywire/wiki/Networking-guide-for-the-official-router#how-to-obtain-the-ip-address-of-a-node-from-the-webinterface-of-the-manager). Adding a label to the list can be accomplished by simply clicking on it and entering the label content with your keyboard.

**Next steps:**
* Continue with updating Debian 8 to 9 by [performing these instructions](https://linuxconfig.org/how-to-upgrade-debian-8-jessie-to-debian-9-stretch).
* Next, you can upgrade your images to include the new manager user interface by [executing the one time upgrade script](https://github.com/SkycoinProject/skywire/tree/master/static/script/upgrade).

***

### User Interface V2
*This section covers the new manager UI. The prepared images right now do not include this UI by default. You may use the provided upgrade script to upgrade your prepared images to the latest software version of Skywire.*

Open a new browser tab and visit ```192.168.0.2:8000```. The Skywire manager web interface will appear:

![manager_login_new_UI](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/skywire%20installation%20official%20images/login.png)

Login with the password **1234**, you are forced to change it immediately and re-login afterward.
A successful installation should look like this: 

![manager_7nodes_new_UI](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/skywire%20installation%20official%20images/node_list.png)

*Note: keep in mind 1 node is missing due to the fact that your laptop is connected. You are advised to follow the networking guide to fix this. In this example node1 was unplugged from the Skyminer router, node0 represents the manager node.*

If you click on the 64-character key of the node, it should look like the following:

![manager_node_new_UI](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/skywire%20installation%20official%20images/node_overview.png)

You should verify for all nodes that they are connected to the correct discovery server. By clicking on `Discovery` you should look at this screen with the following discovery server address
```
testnet.skywire.skycoin.com:5999-028ec969bdeb92a1991bb19c948645ac8150468a6919113061899051409de3f243
```

![discovery_new_UI_new](https://raw.githubusercontent.com/asxtree/skywire/patch-1/binary_data_storage/pictures/Verify_connected/node_discovery_newUI_new.png)

Additional to that you should look for your keys on the [discovery website](http://testnet.skywire.skycoin.com:8001/) to be sure that your uptime is being counted. Check out [this guide](https://github.com/SkycoinProject/skywire/wiki/Online-Status-Verification-User-Guide) to get further instructions on how to stay online.

If everything looks good you can label them by their IP addresses using this [method](https://github.com/SkycoinProject/skywire/wiki/Networking-guide-for-the-official-router#how-to-obtain-the-ip-address-of-a-node-from-the-webinterface-of-the-manager). Adding a label to the list can be accomplished by simply clicking on it and entering the label content with your keyboard.
