## Introducing Yocto

The OpenEmbedded project (OE) appeared following early work related to OpenZaurus (which used Buildroot). The limitations of the Buildroot version at the time (2003) - and probably its static approach - led the three main developers (Chris Larson, Michael Lauer, and Holger Schurig) to define their own build tool consisting of two separate projects:

* A set of recipes (OpenEmbedded-Core)
* A tool for building and managing recipes (BitBake)

The project was at the time quite complex to use due to a severe lack of documentation. Its integration in 2010 into the Yocto project (official project of the Linux foundation) made it possible to rationalize the architecture and make its use more accessible. Yocto is therefore a hat project integrating various free projects such as OpenEmbedded, BitBake, Poky as well as the big names in the industry both in terms of hardware and software (Intel, TI, NXP, Xilinx, Wind River, etc.).
As a result, Yocto is now an industrial reference and it is used by hardware manufacturers to provide their Embedded Linux BSP. It is also the basis of solutions from software publishers such as those of Wind River. Other major projects in embedded computing dedicated to automobiles (IVI for In Vehicle Infotainment) such as AGL (Automotive Grade Linux) are also based on Yocto.

### The Yocto layers principle

Yocto's approach is very different from Buildroot. Indeed, Yocto is based on a layered architecture (layers) containing metadata and allowing to build the image of a reference distribution named Poky and to enrich this image by adding other layers (hence new recipe). 
Only the three essential layers (i.e. meta, meta-poky and meta-yocto-bsp) are provided by the Yocto project (in yellow on the diagram below).

<figure align="center">
    <img src=pictures/yocto_layers.png width="500">
    <figcaption><i>Yocto layers</i></figcaption>
</figure>

sss
