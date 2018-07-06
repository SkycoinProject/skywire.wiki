![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

### Skywire installation guide using the prepared images 

*This guide assumes that you have read and understood the readme.md, downloaded the official images or installed Skywire from source and do every step exactly the way it is described. 
Misconduct will lead to an inability to connect and to potential reflashing. It is very important that there is no IP collision with your existing home router subnet. 
The default settings of the official images, as well as the router of the Skyminer, are using the 192.168.0.0/24 subnet.*

#### Table of Contents
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Usage](#usage)
* [Adjustments](#adjustments)

***

## Introduction
This guide will teach you how to deploy a script, that will backup all `.skywire` folders of your nodes. The `.skywire` folder contains the public key of your node, as well as the several app keys. Backing them up allows you to easily restore them in case your sd cards get corrupted etc.
The script in this guide can be used without any adjustment if you are using the official prepared images. If you are not using the prepared images, you have to adjust it just a little bit, but that is fairly easy and will be explained in here as well.

## Requirements
* Running Skywire manager & node(s)
* SSH access, i.e. port forwarding rules dependent on your network topology (see this [guide])
* sftp client like [FileZilla](https://filezilla-project.org/)
* SSH client like [putty](https://www.putty.org/) if you're on Windows 

## Usage

### Backup the .skywire folders onto the manager pi

Please login to your manager pi via SSH/using putty. To accomplish this you need the IP of your Skyminer router, if you don't know how to get it look [here](https://github.com/skycoin/skywire/wiki/Networking-guide-for-the-official-router#obtain-ip-address-within-your-home-network).

Login via SSH:

![SSH_login](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/SSH_login.png)

Then you execute

`nano backup.sh`

and paste this content
```
#!/bin/bash
#backup .skywire folder of the manager
cp -r /usr/local/skywire/go/bin/.skywire 192.168.0.2
#backup .skywire folder of the secondary pi's
USERNAME=root
HOSTS="192.168.0.3 192.168.0.4 192.168.0.5 192.168.0.6 192.168.0.7 192.168.0.8 192.168.0.9"
for HOSTNAME in ${HOSTS} ; do
    scp -r ${USERNAME}@${HOSTNAME}:/usr/local/skywire/go/bin/.skywire /root/"${HOSTNAME}"
done
```
Save the file via ctrl+x and yes.

Next make the file executable via `chmod +x backup.sh`.

Once that is done you can execute the script, you then will be queried to enter the passwords of your nodes 1-7 one after another.

![executed](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/executed.png)

*As you can see there is a different amount of files getting transfered for each node. This is due to the fact, that for example if you never have started the SSH Server within the manager you will not have a `sshs` or `sshc` folder etc.* 

After that check if it was successful by executing `ls`:
You should see folders `192.168.0.2 192.168.0.3 etc. up to 192.168.0.9` in there.

![folders](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/folders.png)

### Download backup folders to your computer using FileZilla

Please open the FileZilla client and connect to the manager pi by entering the IP of the Skyminer router just like above in Putty, user is `root`,the port and password stays the same.

![Filezilla](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/FileZilla_login.png)

Answer with 'yes':

![ssh_key_popup](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/ssh_key_popup.png)

First you should navigate to the directory in which you want to store the backup folders, this can be done on the left side of the screen. By using a right click you are able to create new directories if that is necessary.

![location_backup_left](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/navigation_left.png

On the right side of the screen you can see the backup folders located on the manager pi.

![location_backup_right](https://github.com/Asgaror/skywire/blob/binary_data_storage/pictures/backup%20guide/navigation_right.png)

Once you have navigated to the dedicated directory that shall store the backup folders, you can download them by using a right click and then click on 'Download'.

![first_download](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/download_first.png)

As you can see on the left side is the previously downloaded first backup folder already being displayed.

Download all backup folders, i.e. folders `192.168.0.2 192.168.0.3 etc. up to 192.168.0.9`.

![second_download](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/download_second.png)

After you downloaded all backup folders you're done, the screen in FileZilla should look like this:

![finish](https://raw.githubusercontent.com/Asgaror/skywire/binary_data_storage/pictures/backup%20guide/finish.png)

***

## Troubleshooting

### Adjust the script to work with other IPs
If the location of the `.skywire` folders is the same and you are also using root as a user then you only have to change the following line:
```
HOSTS="192.168.0.3 192.168.0.4 192.168.0.5 192.168.0.6 192.168.0.7 192.168.0.8 192.168.0.9"
```
to 
```
HOSTS="IP_NODE_1 IP_NODE_2 IP_NODE_3 IP_NODE_4 IP_NODE_5 IP_NODE_6 IP_NODE_7 IP_NODE_8 IP_NODE_9"
```
where you have to replace `IP_NODE_1 IP_NODE_2` etc. with the IPs of your nodes. 

Keep in mind that the IPs are starting with your **first node and not with the IP of the manager!**

### Adjust the script to work with a different user than root
If the location of the `.skywire` folders is the same and the IPs are the same (if not go [here](https://github.com/skycoin/skywire/wiki/_new#adjust-the-script-to-work-with-other-ips)) then you have to change the following line:
```
USERNAME = your_username
```
to the user you are using on the pi's. 

### Adjust the script to work with a different location of the .skywire folder
If the location of the `.skywire` folder differs then you just have to adjust the following lines in the script:

```
cp -r /path/to/folder/.skywire manager_backup
```
as well as 
```
scp -r ${USERNAME}@${HOSTNAME}:/path/to/folder/.skywire /root/"${HOSTNAME}"
```
keep in mind that dependent on the user you're using you might want to change `/root/"${HOSTNAME}` as well to fit your needs.

### Adjust the script to work on a raspberry pi with user pi
**Not tested yet, use at your own risk as long as this message is being displayed.**

Assuming your `.skywire` folder is located in `/home/pi/go/bin/.skywire` the script would look like this:
```
#!/bin/bash
#backup .skywire folder of the manager
cp -r /home/pi/go/bin/.skywire manager_backup
#backup .skywire folder of the secondary pi's
USERNAME=pi
HOSTS="192.168.0.3 192.168.0.4 192.168.0.5 192.168.0.6 192.168.0.7 192.168.0.8 192.168.0.9"
for HOSTNAME in ${HOSTS} ; do
    scp -r ${USERNAME}@${HOSTNAME}:/home/pi/go/bin/.skywire /home/pi/"${HOSTNAME}"
done
```
The rest of the steps in the guide stay the same.
