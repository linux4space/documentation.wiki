## Introducing Yocto

The OpenEmbedded project (OE) appeared following early work related to OpenZaurus (which used Buildroot). The limitations of the Buildroot version at the time (2003) - and probably its static approach - led the three main developers (Chris Larson, Michael Lauer, and Holger Schurig) to define their own build tool consisting of two separate projects:

* A set of recipes (OpenEmbedded-Core)
* A tool for building and managing recipes (BitBake)

The project was at the time quite complex to use due to a severe lack of documentation. Its integration in 2010 into the Yocto project (official project of the Linux foundation) made it possible to rationalize the architecture and make its use more accessible. Yocto is therefore a hat project integrating various free projects such as OpenEmbedded, BitBake, Poky as well as the big names in the industry both in terms of hardware and software (Intel, TI, NXP, Xilinx, Wind River, etc.).
As a result, Yocto is now an industrial reference and it is used by hardware manufacturers to provide their Embedded Linux BSP. It is also the basis of solutions from software publishers such as those of Wind River. Other major projects in embedded computing dedicated to automobiles (IVI for In Vehicle Infotainment) such as AGL (Automotive Grade Linux) are also based on Yocto.

### The Yocto layers principle

Yocto's approach is very different from Buildroot. Indeed, Yocto is based on a layered architecture (layers) containing metadata and allowing to build the image of a reference distribution named Poky and to enrich this image by adding other layers (hence new recipe). 
Only the three essential layers (i.e. meta, meta-poky and meta-yocto-bsp) are provided by the Yocto project (in yellow on the diagram below).

[[https://github.com/linux4space/documentation/blob/master/pictures/yocto_layers.png]]

You can then add external layers related to hardware (BSP), to graphics systems like Qt or to business components (in blue on the diagram). As we can see in the list of listed layers, a layer is named meta-<name-of-layer> and concretely corresponds to a tree structure of subdirectories containing recipes. 
Add to this that Yocto provides a large number of “classes” to greatly simplify the writing of recipes (for example, we can cite the autotools, cmake or module classes - for Linux modules/drivers).

### Using Yocto with the Raspberry Pi
In order to close this brief introduction to Yocto, we reproduce below the construction of a simple image intended for the Raspberry Pi 3 board.

Loading the source from the Yocto project repository. The branch is the name of the Yocto release (zeus, dunfell, etc.).

`$ git clone -b <yocto-branch> git://git.yoctoproject.org/poky`

Loading the BSP layer for the Raspberry Pi (using the same branch name)

`$ cd poky`
`$ git clone -b <yocto-branch> git://git.yoctoproject.org/meta-raspberrypi`

Creating a build directory

`$ source oe-init-build-env rpi3-build`

Adding the BSP layer

`$ bitbake-layers add-layer ../meta-raspberrypi`

Setting the target name (defined by the MACHINE variable)

`$ echo "MACHINE = \"raspberrypi3\"" >> conf/local.conf`

Building an image, such as the minimal one

`$ bitbake core-image-minimal`

Writing the image to a Micro-SD

`$ sudo dd if=<path>/core-image-minimal-raspberrypi3.wic of=/dev/mmcblk0`

### Using the "repo" tool

The procedure may vary slightly depending on the hardware target used (and therefore the BSP) but the principle remains the same. Indeed, some BSPs use Google's `repo` tool to download layer sources. The `repo` tool is very efficient for managing multiple layers. It was designed by Google in order to manage the layers used in AOSP (Android Open Source Projects) which uses several hundreds of layers. 
Similarly the `oe-init-build-env` script is replaced by another script, such as `setup-environment` . 

<pre>
$ repo init -u https://github.com/my-project/my-repo-manifest.git -b &lt;branch-name&gt;
$ repo sync
$ source setup-environment -m &lt;machine-name&gt;
$ bitbake &lt;image-name&gt;
</pre>

