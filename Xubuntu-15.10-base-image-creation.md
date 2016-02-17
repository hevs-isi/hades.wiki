* Install xubuntu 15.10 using virt-manager
    * 8 go disk
    * download while installing + proprietary
    * swiss french keyboard
    * cluster user with standard credential
    * automatic login
* After the install
    * suto apt-get install openssh-server x11vnc
    * rm /etc/hostname # will enable hostname from dhcp
    * noatime for /
