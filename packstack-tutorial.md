# Setting up local OpenStack environemt
This is a quick tutorial for setting up OpenStack environment on your development machine. We will be using [Packstack](https://wiki.openstack.org/wiki/Packstack) tool which is able to setup ALL the OpenStack Mitaka components (as opposed to DevStack that is unable to setup Newtron and some other components).

The setup is quite simple, yet it should take you about an hour.

## What will be the result
Following this tutorial you will end up with Virtualbox VM that:
- will have CentOS 7 operating system with or without GUI (we've opted-in for non-GUI)
- will be consuming about 4 GB disk on fresh install and will require 6 GB RAM
- will have a single network adapter attached (bridged type). VM will be able to access internet thru this adapter and also OpenStack will allocate Floating Ips that will be reachable from your local network thru this adapter. This means that you will be able to ping/ssh to OpenStack instances by their floating IP from any device connected to your physical router.
- will have OpenStack Mitaka installed and working with all of its components (Horizon will be accessible at http://{centos-vm-ip}/dashboard also from your host system)

## Definitions
* `CentosVM` refers to Virtualbox VM with CentOS 7 operating system where the OpenStack is installed.
* `{centos-ip}` refers to the static IP of `CentosVM`. In my case it was 192.168.0.26.
* `{centos-gw}` refers to default gateway of `CentosVM`. This is where your physical router is. In my case it was 192.168.0.1.
* `{centos-cidr}` refers to your router's CIDR. In my case it was 192.168.0.0/24.

## Installation Steps
1. Create Virtualbox VM with CentOS guest
2. Install packstack
3. Install OpenStack Mitaka using packstack
4. Configure br-ex network bridge
5. Create OpenStack networks using neutron
6. Test

### Create Virtualbox VM with CentOS guest
We will not go into details here. 
Use Virtualbox GUI to create new VM. Use "Linux" type and "Red Hat (64-bit)" version, 100GB vdi HDD and install CentOS 7 on it (core packages are enough).

NETWORKING: let VM have one "Bridged Adapter". It is important that you set it's **Promiscouous Mode** to "Allow All" in order to be able to access OpenStack instances from outside the CentOS VM.

This VM is what we refer to as `CentosVM` and it's IP is what we refer to as `{centos-ip}`. Make sure that IP will persist. In our case it was done by adding a static MAC-to-IP mapping to the DHCP server (using router's GUI).

### Install packstack
Add following entries to the /etc/environment:
```
LANG=en_US.utf-8
LC_ALL=en_US.utf-8
```
Disable NetworkManager:
```
sudo systemctl disable firewalld
sudo systemctl stop firewalld
sudo systemctl disable NetworkManager
sudo systemctl stop NetworkManager
sudo systemctl enable network
sudo systemctl start network
```
Install packstack:
```
sudo yum install -y centos-release-openstack-mitaka
sudo yum update -y
sudo yum install -y openstack-packstack
```


