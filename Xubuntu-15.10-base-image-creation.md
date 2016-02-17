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
    * create the file /etc/X11/Xsession.d/00_x11vnc containing `x11vnc -auth guess -listen localhost -rfbport 5900 &`
