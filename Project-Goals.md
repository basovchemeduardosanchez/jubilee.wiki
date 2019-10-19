The Jubilee project is intended to deliver an extensible motion platform to anyone who puts the time into building one. It does so through two means: (1) through a highly reliable toolchanging system and (2) through a hot-swappable bed platform. In this sense, Jubilee is not exclusively a multimaterial 3D printer, but rather *an API for motion*, a platform extensible enough to solve a range of non-loadbearing automation applications.

![](img/jubilee_splash.png)

To serve a broad audience of both novices and experts, Jubilee is designed for ease of assembly such that machine builders of all skill levels may enjoy the new advantages of automatic toolchanging. The design is kept as simple as possible without sacrificing performance or reliability.

## A Common Tool Library via a New Open Standard
Jubilee's toolchanger is designed to be compatible with E3D's tool plates with the intent of establishing a library of interchangeable tools across a range of printers. This goal maximizes the utility of community-driven efforts to create new heads as a tool's target hardware is broad, not specific.

# Design Objectives
Jubilee is designed following a number of design objectives which we list here.
## Fabricatability
Jubilee is designed according to a design principle that we like to call *fabricatability.* That is:
* the design should be reproducible in single quantities without relying on high volume purchases
* the constituent components should be broadly accessible to an international audience
* the design should present all necessary trade-specific knowledge up-front via documentation
* the design should be reproducible with commonly available unspecialized fabrication equipment
* the design should maximize compatibility with generic stock parts where possible

Think of it as a specific flavor of *design-for-manufacturing* where the manufacturer is a single person, someone who may not have access to milling and turning machines or the knowledge of how to use them. This person also shouldn't need the fine motor skills of an experienced craftsperson to assemble parts.

## Other Objectives
Apart from fabricatability, here's a few other principles that we adhered to:
* 3D printed parts should minimize the use of support material
* 3D printed parts should avoid features requiring support material where dimensional accuracy is required
* 3D printed parts should be simple enough to print correctly on a broad range of affordable (under $1000) printers.
* the hardware design should be reproducible to the same level of fidelity by both novice and expert without relying on knowledge outside the documentation. External references are OK, however.
* Dimensional accuracy should be achieved through (1) *exact constraint design principles*, (2) a reliable manufacturing process, or (3) measurement/alignment tools, but not through the motor skills or judgment of the assembler. 
    * As a restatement from above: where possible, parts should fit together *digitally*. That is, features where parts connect together should fully constrain both parts such that they do not require fine tuning to seat in their proper positions.

## Exceptions
Nothing is perfect, though! And Jubilee has a few minor exceptions to the guidelines above. Specifically, three parts must be machined with metalworking tools, as reliable printed, laser-cut, or handmade parts would increase the expertise barrier to entry.