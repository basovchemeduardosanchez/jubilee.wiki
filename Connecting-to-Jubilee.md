This page assumes you are connecting to Jubilee via an Ethernet connection, and it will guide you to setting up a machine with a fixed ip address. We connect using this [USB-to-Ethernet Dongle](https://www.amazon.com/dp/B00M77HMU0/ref=vp_m_pb_hdqs_lp_B00AQM8586_pd?_encoding=UTF8&pd_rd_i=B00M77HMU0&pd_rd_w=vMpXz&pf_rd_p=8a525c37-da06-486f-a270-5b6189e34cb1&pf_rd_r=b0bf4f97-5041-437b-9bed-4f4205049680&pd_rd_r=b0bf4f97-5041-437b-9bed-4f4205049680&pd_rd_wg=S9G9L&th=1&psc=1).


## Prerequisites
In Jubilee's *config.g* file, you must first set a fixed IP address.
```
M552 P192.168.1.2 S1                    ; Use Ethernet with a static IP
M554 192.168.1.3                        ; Gateway
M553 P255.255.255.0                     ; Netmask
```
This is already done for you in the [default config](https://github.com/machineagency/jubilee/blob/master/software/duet_config_files/sys/config.g) file.

From here, there are separate instructions for [Windows](https://github.com/machineagency/jubilee/blob/master/software/duet_config_files/sys/config.g), [Mac](https://github.com/machineagency/jubilee/wiki/Connecting-to-Jubilee#on-mac), and [Ubuntu Linux](https://github.com/machineagency/jubilee/wiki/Connecting-to-Jubilee#on-ubuntu).

## on Windows:
If you have a usb-to-ethernet dongle, plug it in now.

Open the Control Panel. Select _Network and Internet_ and click on _Change adapter Settings_.

Right-Click on the network adapter for this dongle and select _Properties_.

Select Internet Protocol Version 4 (TCP/IPv4).

Click the Properties button.

![](https://i3g4v6w8.stackpathcdn.com/wp-content/uploads/2017/09/ethernet0-properties-windows-10.jpg)

Select Use the following IP address.

Set the IP Address to __192.168.1.3__. (You can also change it to whatever you like, provided that this setting matches the _Gateway_ setting of the config file.) Set the netmask to __255.255.255.0__. Leave the gateway blank.

Exit this window and the control panel. 

You're setup! Power up the machine, open a browser, and navigate to the machine's ip address: 192.168.1.2 ([this page](http://192.168.1.2) if you used the same ip address).

## on Mac

If you have a usb-to-ethernet dongle, plug it in now.

Open the System Preferences. Select _Network_ and click on _USB/10/1000/LAN_.

Use the following settings: 

Configure IPv4: Manually 

IP address: __192.168.1.3__ 

Subnet Mask: __255.255.255.0__ 

Router: leave blank 

Exit this window and the system preferences. 

You're setup! Power up the machine, open a browser, and navigate to the machine's ip address 192.168.1.2 ([this page](http://192.168.1.2) if you used the same ip address).

## on Ubuntu:
If you have a usb-to-ethernet dongle, plug it in now.
Open your network settings and click on the gear near the wired connection that corresponds to the dongle.

![](img/ubuntu_network_setup.png)

Give the connection a name.
We called it _static\_duet\_connection_.

![](img/name_network.png)

Next, set a static ip address with the following settings:
Note that this IP address can be whatever you like, but it will need to match the gateway of the machine's config.g settings.

![](img/addresses.png)

You're setup! Power up the machine, open a browser, and navigate to the machine's ip address ([this page](http://192.168.1.2) if you used the same ip address).

Note that these IP address settings will now be tied to this particular dongle until you change or remove them.
