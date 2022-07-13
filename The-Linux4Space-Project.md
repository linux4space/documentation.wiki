## Introducing the Linux4Space project

Not so long ago, getting Linux running on a satellite was unthinkable, mainly because of limited computing power. In the context of “New Space” approaches, new high-performance payloads are emerging, centralized or possibly distributed on several nodes of a swarm or a constellation of satellites.

These improvements allow to consider new processing on board, which until now were not
considered or only reserved for the ground segments. On the other hand, time to market and costs must be more and more limited for competitiveness. In this sense, Linux offers scalability and portability, so the user applications can be used in other more powerful boards with Linux support. 
Linux also offers a huge amount of HPC oriented high- quality software, available out-of-the-box with a great community. Keeping in mind the need to reduce development time, Linux opens the door to applications coded in other languages than C, which can avoid a waste of time by having to rewrite an application.

Moreover, there is no open Embedded Linux distribution answering today’s space needs.
The purpose is to start from the results of previous activities about a Linux distribution for space applications started at the CNES (the french space agency)  in 2020. The result was a prototype based on the [Yocto Project](http://yoctoproject.org), running on a Zynq Ultrascale+ board.

For software reliability reasons, this distribution should now be tailored and included in a partition to ensure spatial and temporal segregation using [Xtratum New Generation (XNG)](https://fentiss.com/products/hypervisor) . Nevertheless, running Linux in native mode is also considered.

Project activities will initially focus on the Xilinx Zynq7000 and Ultrascale+ SoC and the Raspberry Pi 3. However, the activity shall also consider that other targets (such as ARM Cortex A72, LEON,  RISC-V) will have to be supported either in the near future or in the frame of the current activity.

Initially a minimal version of the distribution is available (including binaries for Zynq and Raspberry Pi 3). The Zynq version includes a SpaceWire demonstrator using a real IP provided by the CNES ([SpaceWire Light](https://opencores.org/projects/spacewire_light)). Both versions include a demonstrator based on the [SpaceWire RMAP Library](https://github.com/yuasatakayuki/SpaceWireRMAPLibrary).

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

<pre>
$ cd poky
$ git clone -b &lt;yocto-branch&gt; git://git.yoctoproject.org/meta-raspberrypi
</pre>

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

## Building the Linux4Space image

The procedure is available in the [meta-linux4space](https://github.com/linux4space/meta-linux4space) layer documentation.

## Testing the Linux4Space image

Some information about SpaceWire demonstrations are avalable in the [SpaceWire](https://github.com/linux4space/meta-linux4space#spacewire) section of the documentation.

## Adding a new platform (or new software)

Please read the [development](https://github.com/linux4space/meta-linux4space#development) section of the documentation.

## Time and Space Partitioning (TSP) in the space industry

TBD (CNES)
 
## Roadmap

TBD

## How to contribute

Please contact [Simon Corbin](mailto:Simon.Corbin@cnes.fr) from the CNES.




