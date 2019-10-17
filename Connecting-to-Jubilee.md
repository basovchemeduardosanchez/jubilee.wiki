Configuration and Bringup tools for a Jubilee Printer


# Network Setup

## on Windows:
If you have a usb-to-ethernet dongle, plug it in now.

Open the Control Panel. Select _Network and Internet_ and click on _Change adapter Settings_.

Right-Click on the network adapter for this dongle and select _Properties_.

Set the IP Address to __192.168.1.3__. (You can also change it to whatever you like, provided that this setting matches the _Gateway_ setting of the config file.) Set the netmask to __255.255.255.0__. Leave the gateway blank.

Exit this window and the control panel. 

You're setup! Power up the machine, open a browser, and navigate to the machine's ip address ([this page](http://192.168.1.2) if you used the same ip address).

## on Ubuntu:
If you have a usb-to-ethernet dongle, plug it in now.
Open your network settings and click on the gear near the wired connection that corresponds to the dongle.

![](pics/ubuntu_network_setup.png)

Give the connection a name.
We called it _static\_duet\_connection_.

![](pics/name_network.png)

Next, set a static ip address with the following settings:
Note that this IP address can be whatever you like, but it will need to match the gateway of the machine's config.g settings.

![](pics/addresses.png)

You're setup! Power up the machine, open a browser, and navigate to the machine's ip address ([this page](http://192.168.1.2) if you used the same ip address).

Note that these IP address settings will now be tied to this particular dongle until you change or remove them.
