# Setting up the Pi 3 controller

Download the Clusterhat imaged from 8086.net. Chooses the CNAT version for ease of set up.

Boot up Pi, set password and localisation.

Set the controller pi hostname to pi0 to be inline with the above naming schema

sudo hostname pi0\
sudo vi /etc/hostname # change the hostname in this file\
sudo vi /etc/hosts # change ‘controller’ to pi0

Generate SSH key:

ssh-keygen -t rsa -b 4096\
cat \~/.ssh/id_rsa.pub

Set up ssh names in \~/.ssh/config

Host p1\
&emsp; Hostname 172.19.181.1\
&emsp; User pi\
Host p2\
&emsp; Hostname 172.19.181.2\
&emsp; User pi\
Host p3\
&emsp; Hostname 172.19.181.3\
&emsp; User pi\
Host p4\
&emsp; Hostname 172.19.181.4\
&emsp; User pi

Next we set up a usb disk for shared data.

Use lsblk to show device info 

sudo mkfs.ext4 /dev/sda1 (or sd** as found from lsblk  
sudo mkdir /media/Storage  
sudo chown nobody.nogroup -R /media/Storage  
sudo chmod -R 777 /media/Storage 

Use blkid to find the UUID for fstab 

sudo vi /etc/fstab 

Add the following line to the bottom of the fstab file: 

UUID=a13c2fad-7d3d-44ca-b704-ebdc0369260e /media/Storage ext4 defaults 0 2 

Install NFS server on p0: 

sudo apt-get install -y nfs-kernel-server 

Update the exports file: 

/media/Storage 172.19.181.0/24(rw,sync,no_root_squash,no_subtree_check) 

sudo mount /media/Storage 

sudo exportfs -a 

[Home](home)