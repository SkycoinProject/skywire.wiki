![skywire logo](https://user-images.githubusercontent.com/26845312/32426764-3495e3d8-c282-11e7-8fe8-8e60e90cb906.png)

### Skywire installation guide on Ubuntu Server

*This guide assumes that you have read and understood the readme.md and installed Skywire using one of the several guides on this wiki.*


#### Table of Contents
* [Introduction](#introduction)
* [Requirements](#requirements)
* [Setup](#setup)
* [Usage](#usage)

***

## Introduction
This guide outlines the necessary steps to add the Skywire software to the systemd services so that it automatically starts at boot. This way you don't have to manually start the manager & node processes each time you reboot your boards. 

## Requirements
* Installed Skywire Software on the board and image of your choice

## Usage
Setting up the Systemd service for executing Skywire at boot.

### Use official systemd service on Raspberry Pi

Change directory to systemd via:
```
cd /etc/systemd/system
```
#### Create the Skywire manager service file using the text editor nano:
```
sudo nano skymanager.service
```
Paste the following content into the file: 
```
[Unit]
Description=Skywire Manager
After=network.target

[Service]
WorkingDirectory=/home/pi/go/bin
Environment="GOPATH=/home/pi/go" "GOBIN=$GOPATH/bin"
ExecStart=/home/pi/go/bin/manager -web-dir /home/pi/go/src/github.com/skycoin/skywire/static/skywire-manager
ExecStop=kill
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```
#### Create the Skywire node service file using the text editor nano:
```
sudo nano skynode.service
```
Paste the following content and replace `ip_of_manager` with the respective IP address of your manager pi:
```
[Unit]
Description=Skywire Node
After=network.target

[Service]
WorkingDirectory=/home/pi/go/bin
Environment="GOPATH=/home/pi/go" "GOBIN=$GOPATH/bin"
ExecStart=/home/pi/go/bin/node -connect-manager -manager-address ip_of_manager:5998 -manager-web ip_of_manager:8000 -discovery-address discovery.skycoin.net:5999-034b1cd4ebad163e457fb805b3ba43779958bba49f2c5e1e8b062482904bacdb68 -address :5000 -web-port :6001
ExecStop=kill
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Next, you need to add the services to systemctl. Perform the following steps _only_ on the manager board:
```
sudo systemctl daemon-reload
sudo systemctl enable skymanager.service
sudo systemctl enable skynode.service
sudo systemctl start skymanager.service 
sudo systemctl start skynode.service 
```
Perform the following steps on all secondary boards:
```
sudo systemctl daemon-reload
sudo systemctl enable skynode.service 
sudo systemctl start skynode.service 
```

That's it, you're done. From now all your boards will autostart the Skywire software.

*** 


### Use official systemd service on Orange Pi Prime
Edit .bashrc and comment the initial env
```
nano /root/.bashrc
```

Find the following lines and comment them by writting # in the begining of each line, like:
```
#export GOROOT=/usr/local/go
#export GOPATH=$HOME/go
#export GOBIN=$GOPATH/bin
#export PATH=$PATH:$GOBIN
```

Pull the latest updates from github:
```
cd /root/go/src/github.com/skycoin/skywire/
git reset --hard
git pull
cd cmd/
go install -v ./...
```

Create a symbolic link skywire.defaults env file to /etc/skywire
```
cd /etc/default
ln -s /root/go/src/github.com/skycoin/skywire/static/script/skywire.defaults skywire
```

Modify skywire.defaults env file
```
nano /etc/default/skywire
```

```diff
# Default variables for the entire skywire work, this needs to be in
# the environment to make it work properly

# IP of the manager, by default 192.168.0.2
# if you use a custom IP set just change the manager IP
# here to apply it system wide.
- MANAGER_IP=192.168.0.2                                             - Change the IP with your manager IP

# Go related variables
GOROOT=/usr/local/go
- GOPATH=/usr/local/skywire/go                                       - Replace with your actual GOPATH like ${HOME}/go
- PATH="/usr/local/go/bin:/usr/local/skywire/go/bin:${PATH}"         - Replace with ${GOROOT}/bin:${GOPATH}/bin:${PATH}
```

In the end it should look like this but pay attention to your IP, this is just an example:
```
# Default variables for the entire skywire work, this needs to be in
# the environment to make it work properly

# IP of the manager, by default 192.168.0.2
# if you use a custom IP set just change the manager IP
# here to apply it system wide.
MANAGER_IP=192.168.2.2

# Go related variables
GOROOT=/usr/local/go
GOPATH=${HOME}/go
PATH=${GOROOT}/bin:${GOPATH}/bin:${PATH}
```

Press `CTRL+x` then type `y` and press `ENTER` key to save and exit.

Modify 
