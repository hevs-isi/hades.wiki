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
    * create the file /lib/systemd/system/x11vnc.service with the following contains:
```
#/lib/systemd/system/x11vnc.service
[Unit]
Description=Start x11vnc at startup.
After=multi-user.target

[Service]
Type=simple
ExecStart=/usr/bin/x11vnc -auth guess -forever -loop -noxdamage -repeat -listen localhost -rfbport 5900 -shared
[Install]
WantedBy=multi-user.target
```

    * systemctl daemon-reload
    * systemctl enable x11vnc
    * service x11vnc start
