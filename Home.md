# Welcome to the E2SAR wiki!

## Overview

E2SAR (EJFAT Event Segmentation And Reassembly) is a library for streaming event data from science instruments through FPGA-based EJFAT hardware-assisted load-balancers (LBs) developed by ESnet and Jefferson Lab (EJFAT stands for ESnet JLab FPGA Accelerated Transport). It is intended for integration with streaming science applications where the instrument (source of data) is separated from the consumers of event data, data rates are presumed to be high (10s to 100s of Gbps) and no single event consumer is able to consume the entire stream, thus requiring intelligent splitting and load balancing of the event stream across multiple consumers.

The key features of EJFAT are:
- All events are sent as a stream of UDP packets. EJFAT is uni-directional. 
- Coherence - a single event is processed by a single server and is never split
- Scale-up - by adding more FPGAs to the cluster, bandwidth can scale to Terabits-per-second
- Scale-out - by adding more servers dynamically, streaming needs of even most demanding applications can be met
- No server is sent more work than it is able to process

Architectural invariants:

- A single event is assumed to always be processed by a single server
- Event numbers are unique within a given time period of reasonable length (i.e. don't roll over often)
- LB address(es) is known ahead of time. Switching between LBs in case of failure (LB or network in-between) is left to the application

![E2SAR deployment options](fig/ejfat-sar-yak.png)

E2SAR defines two types of headers - LB and RE (Reassembly). The LB header serves to provide data to the LB, while RE header contains event metadata and serves to reassemble events at the consumer.

E2SAR's basic job is to
- Fragment event data (presumed to be large) into *UDP* packets with LB and RE headers prepended
- Efficiently stream fragments to the LB (send side)
- Efficiently receive portions of the stream intended for the specific consumer, reassemble events and forward them to processing or storage (receive side)
- Communicate with the Control Plane (CP) of the LB to indicate consumer queue occupancy back-pressure information to inform LB balancing decisions
- Allow introspection into its performance to help debug issues

The figure below shows two possible envisioned ways to integrate E2SAR into an application:
- Via direct inclusion of the library into the application code on both sides
- Bump-in-Wire (BIW) where the application send and receive ends communicate with a proxy built around E2SAR

![E2SAR deployment options](fig/e2sar-depl.png)

- Hybrid deployments are also possible (where a sender is the hardware DAQ that already produces packets with correct LB and RE headers)
  - In this case some performance options may not be available, like e.g. selective retransmit

![E2SAR deployment options](fig/e2sar-daq.png)

## Design goals

- A set of well-maintaned software artifacts resuable in different contexts
- Flexibility of development and deployment as well as interfacing to existing systems
- Well-designed abstractions for sending/receiving/performance introspection
- Integration of multiple optimization options (sender and receiver)
- Integration of multiple resilience options (Reed-Solomon, selective retransmit)
- Hide the details of CP interactions and other complexities from the application developer
- APIs consumable in other programming languages (Python)

## Working with EJFAT

The workflow diagram below shows the overview of the process of working with EJFAT.

![E2SAR deployment options](fig/Workflow.png)

The rest of the wiki articles describe these steps in more detail.

## References

- [EJFAT Overview](https://wiki.jlab.org/epsciwiki/index.php/EJFAT_Technical_Design_Overview)
- [UDPLBd Load Balancer Control Plane](https://github.com/esnet/udplbd)
- [How to integrate with EJFAT](https://docs.google.com/document/d/1aUju_pWtHpS0Coesu8dC7HP6LbuKBJZqRYAMSSBtpWQ/edit#heading=h.zbhmzz3u1sna)
- [LB API](https://docs.google.com/document/d/1ssw8sye7jExtPCJVejloe8hNkyWOcxEQzVmm45xs5-w/edit#heading=h.b8k68ix2wf30)
- [ejfat-rs repo](https://github.com/esnet/ejfat-rs) (command-line tool for testing)
- [Paper describing architecture and analytical foundations](https://www.epj-conferences.org/articles/epjconf/pdf/2024/05/epjconf_chep2024_10002.pdf)



