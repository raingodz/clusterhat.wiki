# Setting up Slurm on the ClusterHAT

Set up Slurm 

On the Pi 3 (hostname p0)

sudo apt-get install -y slurm-wlm  
cd /etc/slurm-llnl  
sudo Cp /usr/share/doc/slurm-client/examples/slurm.conf.simple.gz .  
sudo Gzip -d slurm.conf.simple.gz  
sudo Mv slurm.conf.simple slurm.conf 

sudo vi /etc/slurm-llnl/slurm.conf 

SlurmctldHost=p0(172.19.181.254)  
SelectType=select/cons_res  
SelectTypeParameters=CR_Core  
ClusterName=cluster  
NodeName=p0 NodeAddr=172.19.181.254 CPUs=2 Weight=2 State=UNKNOWN  
NodeName=p1 NodeAddr=172.19.181.1 CPUs=1 Weight=1 State=UNKNOWN  
NodeName=p2 NodeAddr=172.19.181.2 CPUs=1 Weight=1 State=UNKNOWN  
NodeName=p3 NodeAddr=172.19.181.3 CPUs=1 Weight=1 State=UNKNOWN  
NodeName=p4 NodeAddr=172.19.181.4 CPUs=1 Weight=1 State=UNKNOWN  
PartitionName=mycluster Nodes=p[1–4] Default=YES MaxTime=INFINITE State=UP 

sudo cp slurm.conf cgroup.conf cgroup_allowed_devices_file.conf /media/Storage 

# Set up Slurm client 

Ssh to each of the 4 nodes and: 

sudo apt-get install -y slurmd slurm-client  
sudo cp /media/Storage/slurm.conf /etc/slurm-llnl/slurm.conf  
sudo cp /media/Storage/cgroup* /etc/slurm-llnl  
sudo systemctl enable slurmd   
sudo systemctl start slurmd 

Back on the controller run scontrol and type: 

update nodename=p[1,2,3,4] state=power_up  
update nodename=p[1,2,3,4] state=resume 

Back at the controller terminal we can now run sinfo to get the node states (state should be idle) and then to test something: 

srun --nodes=4 hostname 

This should print out the hostnames of the four nodes. 

[Home](home)