If you have any unanswered questions regarding the installation and use of the model or if you find errors or something missing in the description, feel free to [raise an issue](https://github.com/michaelkirsche/6lowpan4omnet-diy/issues) or contact me.

***

* **Q:**   _Which extension frameworks are supported / can be used with this 6LoWPAN model?_

* **A:**   The model can be integrated and used with INET (v2.0 or newer), INETMANET-2 (v2.0), and MiXiM (v2.2) with Mixnet (to provide IPv6 in MiXiM).

***

* **Q:**   _When I run INET/INETMANET, I get an error "Cannot check library ... /src/libinet.so: undefined symbol: pcap-stats"!_

* **A:**   You probably configured INET/INETMANET to be compiled with _PCAP_ support, yet you did not install libpcap-dev or did not specify the right paths. Simply change the following line in your INET/INETMANET src folder's makefrag file: HAVE_PCAP=no. Then clean your installation ("make cleanall"), re-create the makefiles with IEEE 802.15.4 support ("make makeall") and build INET/INETMANET ("make all") without PCAP support.

***

* **Q:**   _After I build INETMANET, I get an error at startup "... during network initialization: (cCompoundModule)NetIPv6over802154.hybridRouter: Invalid gate Id -1"!_

* **A:**   This is a known error (see [OMNeT bug list](http://dev.omnetpp.org/bugs/view.php?id=650)). You (most likely) configured INETMANET to be compiled with the _xMIPv6_ feature enabled. __xMIPv6 has problems with hosts that combine wireless and wired interfaces, like the _hybridRouter_ in the example simulation scripts. I recommend you to disable either _xMIPv6_ or use examples without the _hybridRouter_.

***

* **Q:**   _Sometimes the simulation breaks with an error "No output gate defined in protocolMapping for protocol number 58"!_

* **A:**   This problem is connected to the way INET and thus INETMANT handle incoming ICMPv6 error messages. It is not a problem of the 6LoWPAN simulation model, it simply occurs because the examples use ICMPv6 pings as example traffic. To fix the error you have to change the handling of ICMPv6 error messages in the function ```void IPv6::handleReceivedICMP(ICMPv6Message *msg)```. Refer to [the following commit](https://github.com/michaelkirsche/inetmanet-2.0/commit/25d9ef43d5780912fbacfa13b66dd6dab9a3ed85) in my INETMANET Github fork to see how I tried to fix this until INET/INETMANET offers a permanent fix.
