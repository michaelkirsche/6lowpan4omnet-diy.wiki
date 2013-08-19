You may need to download and install the following components and packages, depending on your specific environment.

 * [Contiki](http://sourceforge.net/projects/contiki/files/Contiki/) (tested with v2.6)
 * [OMNeT++](http://www.omnetpp.org/omnetpp/cat_view/17-downloads/1-omnet-releases)  (tested with v4.2.2 and v4.3)
 * [INET](http://inet.omnetpp.org/) (tested with v2.0 and v2.1)
 * [INETMANET](https://github.com/aarizaq/inetmanet-2.0)  (tested with v2.0)

Remember that INETMANET is just a branch of INET with additional models and protocols for wireless communication. If you want to use 6LoWPAN with IEEE 802.15.4 support, you have to include the 6LoWPAN module in INETMANET or use [our own IEEE 802.15.4 simulation model for INET](https://www-rnks.informatik.tu-cottbus.de/en/node/1443)!

You also need to get the code from the [Github repository](https://github.com/michaelkirsche/6lowpan4omnet-diy) of the 6LoWPAN model (check the Github page for other clone URLs). You can acquire it in two ways:

 * ``git clone https://github.com/michaelkirsche/6lowpan4omnet-diy.git`` 

   _or_

 * download [a release from the Github repository website](https://github.com/michaelkirsche/6lowpan4omnet-diy/releases) and unpack it

***

#### >>> Goto [Step 1 - Extending Contiki with a new platform](/michaelkirsche/6lowpan4omnet-diy/wiki/Step-1:-Extending-Contiki-with-a-new-platform)
