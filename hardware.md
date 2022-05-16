# Hardware Setup

The Hardware set up is very simple.

The kit comes with:
* 1 x ClusterHAT PCB
* 4 x 12mm standoffs
* 8 x screws
* 4 x stick on feet
* 1 x USB cable

First (making sure no power is connected to anything) you attach the four standoffs with four of the screws.  

Second you plug the USB cable in and thread it over the Pi the top of the pi coming out at the opposite end.  

Third you Place the cluster hat on top of the Pi and make sure it is firmly seated on the GPIO headders.  

Fourth you user the four remaining screws to screw the cluster hat to the standoffs.  

Fifth you connect the threaded usb cable to to the cluster hat.  

Sixth you plug in your four Pi Zeros firmly to the cluster hat.

Notes on power supply: I initially used a 2.5A supply but this was soon apparent tobe lacking in power for this set up, so upgraded to a 5A supply.  I am not sure that going beyond 5A would be safe or advisable.

As a final step, inset the SD cards with the downloaded images.  I chose the CNAT versions for ease of set up.  In addition I connected a 1TB USB disk to the Pi 3 controller to be a shared file system for the cluster.

![clusterhat](uploads/419c592f999ab914d85ecebfaab6f65c/clusterhat.jpg)

[Home](home)