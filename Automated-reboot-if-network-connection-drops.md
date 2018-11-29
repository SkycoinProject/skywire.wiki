![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

### Restart the nodes using an automated script

*This guide assumes that you have read and understood the readme.md and have Skywire already installed and are able to connect via SSH or use the terminal in the web interface.*


#### Table of Contents
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Setup](#setup)

***

## Introduction
The network connection of the Skywire nodes appears to drop off at some rare occasions which often stay unnoticed. This guide will help you to set up measures that reboot your node in case its network connection drops off.

## Requirements
* Skywire already installed
* SSH connection 

## Setup
Login via SSH or open a terminal in the web interface, then create the reboot script:
```
cd ~
nano reboot.sh
```
and paste the following content:
```
#!/bin/bash
if ping -q -c 1 -W 1 8.8.8.8 9.9.9.9 1.1.1.1 >/dev/null; 
then
  echo "IPv4 is up, the network connection is alive" 
else
  echo "IPv4 is down, the network connection is broken."
  reboot 
fi
```
Save via ctrl+x and make the script executable via `chmod +x reboot.sh`.

*Please note that the network connection is only verified by sending a PING request to the 8.8.8.8 DNS server. Downtime of the 8.8.8.8 server would lead to a constant reboot loop of the node. Improvement may be added by using fping and sending PING requests to multiple servers.*  

Next, we need to make a crontab entry so the script gets executed every minute to keep the downtime to a minimum in case the network connection drops off:
```
crontab -e
```
*Choose nano (2) in case you are requested to choose an editor*
Scroll down to the end of the file and paste this line
```
* * * * * /root/check_connection.sh
```

That's it, now your board verifies its network connection every minute and reboots itself in case it cannot ping the DNS server 8.8.8.8