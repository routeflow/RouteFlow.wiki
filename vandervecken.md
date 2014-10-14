# Vandervecken

Vandervecken is a branch of RouteFlow, intended for prototyping SDN concepts running on commercially available OpenFlow hardware (specifically, with OpenFlow 1.3 and multi table support). Because the priority is running on hardware, and on running in networks that carry actual routable traffic, Vandervecken may not have all the experimental features of the main branch.

## Where to get Vandervecken

* LiveCD: http://www.vandervecken.com/vandervecken.iso (currently manually updated - contains a complete system that can run on a single PC for demonstration with software forwarding or can control an external switch).
* Code https://github.com/routeflow/RouteFlow/tree/vandervecken, and https://github.com/routeflow/ryu-rfproxy/tree/vandervecken.

## Supported hardware

Vandervecken is known to work on at least (any OF1.3 switch, preferably with multi table support should work):

* Pica8 3290, 3780, 2.0 and above
* NoviFlow 1132
* Corsa DP6420

## Projects and publications

* CARDIGAN (REANNZ, New Zealand) - distributed router: http://conferences.sigcomm.org/sigcomm/2013/papers/hotsdn/p169.pdf
* FRONT LINE ASSEMBLY (ESNet, USA) - ESnet SDX:Multi-continent SDN BGP peering: https://events.nordu.net/plugins/servlet/conference-attachment/talks/212/386

## Further documentation

* Simple configuration cookbook: https://docs.google.com/document/d/1r2QbRRTbq9ilpmPQSwg4MhbBTx3F5I1Jx0E4osqnsro/edit?usp=sharing

