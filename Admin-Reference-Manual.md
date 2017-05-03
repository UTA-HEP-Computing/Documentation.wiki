# Admin Reference Manual
1. ZFS
2. Managing Users
3. NFS
4. DNS
5. Package Manager Configuration (apt-get)
6. Node setup instructions
7. Common Errors

## 1. ZFS
#### Introduction 

The data stores for both cold storage (**/data**) and user workspaces (**/scratch**) are managed by ZFS. Ubuntu 16.04+ natively supports ZFS and therefore no additional packages are needed. 

#### Standard Commands:
    root@supercomputer:~# zpool status
     pool: scratch
     state: ONLINE
      scan: none requested
    config:
    
    	NAME                                                      STATE     READ WRITE CKSUM
    	scratch                                                   ONLINE       0     0     0
    	    ata-XXXXXXXXXXX-XXXXXXXXXXXXXXX                       ONLINE       0     0     0
    
    errors: No known data errors
    
      pool: data
     state: ONLINE
      scan: scrub repaired 0 in 10h13m with 0 errors on Sun Nov 13 10:37:18 2016
    config:
    
    	NAME                                 STATE     READ WRITE CKSUM
    	data                                 ONLINE       0     0     0
    	  raidz1-0                           ONLINE       0     0     0
    	    sda                              ONLINE       0     0     0
    	    ata-XXXXXXXXXXX-XXXXXXXXXXXXXXX  ONLINE       0     0     0
    	    ata-XXXXXXXXXXX-XXXXXXXXXXXXXXX  ONLINE       0     0     0
    	    ata-XXXXXXXXXXX-XXXXXXXXXXXXXXX  ONLINE       0     0     0
    	    ata-XXXXXXXXXXX-XXXXXXXXXXXXXXX  ONLINE       0     0     0
    	logs
    	  nvme0n1p4                          ONLINE       0     0     0
    	cache
    	  nvme0n1p3                          ONLINE       0     0     0
    
    errors: No known data errors
   
    root@supercomputer:~# zfs list
    #shows live io for pools in 1 second intervals
    sudo zpool iostat -v 1

#### Depreciated drive setup:
In some cases it is helpful to create a vdev with a 'fake' drive with the intent of swapping it out later.

 [[instructions here]]



#### Reference Documentation:
- https://github.com/zfsonlinux/zfs/wiki/Ubuntu
- http://open-zfs.org/wiki/System_Administration
- http://www.howtogeek.com/272220/how-to-install-and-use-zfs-on-ubuntu-and-why-youd-want-to/

#### FAQ
Can non-sudoers use the ZFS commands?
**No**

Can pools be shrunk?
**No**

Is it possible to add drives to an existing vdev?
**No**

## 2. Managing Users
####Introduction
Users are primarily managed via LDAP and therefore may be managed by something like the phpldapadmin web interface or Apache Directory Studio. 

#### Standard Commands:
    TODO

#### Reference Documentation:
- https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-a-basic-ldap-server-on-an-ubuntu-12-04-vps
- https://www.digitalocean.com/community/tutorials/how-to-authenticate-client-computers-using-ldap-on-an-ubuntu-12-04-vps
- https://help.ubuntu.com/community/LDAPClientAuthentication

TBD [[[
On all clients (so users can change passwords):
sudo nano /etc/pam.d/common-password
remove the tag "use_authtok"
]]]

## 3. NFS / Autofs
#### Introduction
The data stores and user home directories are shared throughout the cluster via NFS. Proper configuration of the /etc/exports file is imperative! Autofs is the client daemon of choice to mount exported NFS volume.

####  Standard Commands:
    TODO

#### Reference Documentation:
- https://www.digitalocean.com/community/tutorials/how-to-set-up-an-nfs-mount-on-ubuntu-16-04
- https://help.ubuntu.com/community/Autofs

## 4. DNS

## 5. Package Manager
#### Introduction
Things like unattended upgrades can cause headaches when attempting to debug seemingly random kernel errors. Often the cause of the error can be attributed to the automatic update of the kernel by unattended upgrades or other equivalent software. It is possible that the kernel headers for the current kernel are not installed, or a particular network driver (Mellanox) is not registered with DKMS and therefore the kernel module must be rebuilt for the current kernel version.

#### Standard Commands:
To check the version of the kernel current running.

    root@supercomputer:~# uname -a
    Linux supercomputer 4.4.0-47-generic #68-Ubuntu SMP Wed Oct 26 19:39:52 UTC 2016 x86_64 x86_64 x86_64 GNU/Linux

To install the header files for the version of the kernel current running.

    root@supercomputer:~# apt-get install linux-headers-$(uname -r)

To force a DKMS rebuild of the kernel modules for the version of the kernel current running.

    root@supercomputer:~# /usr/lib/dkms/dkms_autoinstaller start $(uname -r)

##X. Node setup instructions

#### Installation sequence
1. Install Ubuntu Server 16 LTS

 i. partition %s...

 ii. Select ssh server under install packages

2. Update/Upgrade packages

3. Install Nvidia driver

 i. add PPA, blacklist nouveau

 ii. Check nvidia-smi to make sure GPUs are popping up correctly

4. Install CUDA-8

 i. Cuda located in /resource directories on other machines, scp folder (until dedicated nfs mount is up)

5. Copy CUDNN files

 i. insert guide here

6. Setup Autofs

 i. refer to guides above (basically copy config from working machine)

7. Setup LDAP client

 i. also refer to above section

8. Setup the following packages (not ordered):

 i. root

 ii. virtualenv

 iii. Torque 
 
 iv. htop, i7z, iperf

 v. 

#### Things to test
DLKit

iperf speed test on network

Make sure NFS mounts are working / persistent over reboot (Autofs should take care of this)

Test LDAP w/ setting up test account and logging in.

Make sure GPUs are popping up on nvidia-smi

Run tensorflow GPU test.


## Common Errors:
1. Slow login times

    Error Message `Failed to activate service 'org.freedesktop.login1': timed out`

    Fix `systemctl restart systemd-logind`

