# Start up

Obvious first step: power on the Pi 3 controller and log in.

Power on the cluster: sudo clusterhat on  
The cluster can be powered off with the command: sudo clusterhat off

Get info in the cluster: sinfo  
Here we should get a return value which shows we have 4 nodes waiting for us.  
If node state is down, we can change this to idle:  
sudo scontrol update nodename=p[1,2,3,4] state=IDLE

we can use srun to run our first program across the cluster:  
srun --nodes=4 hostname  
we should now get an output from each of the 4 nodes showing their host name.

[home](home)