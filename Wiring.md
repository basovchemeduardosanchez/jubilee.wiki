**This is the OLD OUT-OF-DATE WIKI!**
Please see the [new wiki](https://jubilee3d.com/) from now on.

![](https://media.discordapp.net/attachments/627991213726892033/629913026690285578/IMG_20190816_230747.jpg?width=893&height=670)

## Duet 2 + Duex5 Wiring
### Frame

All wires needed for the frame are called out in the diagram below. This wiring configuration matches the existing config files.

![](https://raw.githubusercontent.com/machineagency/jubilee/master/frame/assembly_instructions/wiring/duet2_frame_wiring.png)

* [Full PDF of Motor Wiring Diagram](https://github.com/machineagency/jubilee/blob/master/frame/assembly_instructions/wiring/duet2_frame_wiring.pdf)

### Tools
Stay tuned for tool harness wiring and suggestions.

Check out the [Crimping page](https://github.com/machineagency/jubilee/wiki/Crimping) for photos of some of the connectors used when wiring Jubilee. 

For starters, check out the [Duet2's Dozuki documentation](https://duet3d.dozuki.com/Guide/2.\)+Wiring+your+Duet/9) for wiring a generic machine.


### Wiring FAQs
* *Why is V- connected to GND?*
Internally, these power supplies do not electrically connect V- to GND. This is for added flexibility from the manufacturer in cases where you might want to stack power supplies to create higher voltages. First off, note that in our situation, the frame is connected to GND. We want V- to be connected to GND such that any detached live wires that contact any metal surfaces short to GND and blow a fuse, disabling the machine but not destroying any other electronics other than the fuse.