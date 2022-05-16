# Setting up the Pi Zero cluster nodes

Power on clusterhat 

sudo clusterhat on 

(sudo clusterhat off switches it off!) 

Due to ssh not being enabled by default we must connect via serial to enable. 

(default user: pi :pass: clusterctrl) 

Minicom -D /dev/ttypi1 

cd /boot/  
sudo touch ssh 

While still on minicom, install ntpdate: 

sudo apt-get install -y ntpdate 

While still on minicom, set up ssh key 

(on p0 copy the pub key from ~/.ssh/id_rsa.pub) 

echo [paste the ssh key here] >> ~/.ssh/authorized_keys 

Reset password 

Repeat above for all 4 nodes. 

Set up nfs client on the 4 nodes 

ssh p[1,2,3,4] 

sudo apt-get install -y nfs-common  
sudo mkdir /media/Storage  
sudo chown nobody.nogroup /media/Storage  
sudo chomod -R 777 /media.Storage  

sudo vi /etc/fstab  

172.19.181.254:/media/Storage /media/Storage nfs defaults 0 0  


Check /etc/hosts.deny for RPC 

sudo mount -a 


[Home](home)