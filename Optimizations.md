# Optimizations

## Overview

Linux kernel provides multiple send- and receive- side optimization options to improve the performance of streaming applications. E2SAR implements a number of these options that can be mixed and matched to the needs of a given application. Note that the availability of the optimizations depends on the version of the kernel and libraries available at the time E2SAR was built. Available optimizations can be listed using `get_Optimizations()` call, optimizations can be selected using `select_Optimizations()` call, selected optimizations can be queried using `get_SelectedOptimizations()` and `is_SelectedOptimization()` calls.

## Socket buffer tuning

By default E2SAR sets socket buffers to 3MB, which is quite conservative. You can use INI config file settings (data-plane.sndSocketBufSize in Segmenter and data-plane.rcvSocketBufSize in Reassembler) or, if using e2sar_perf, then `-b` or `--bufsize`, to set the socket buffer size always in bytes. 

Note, however, that E2SAR cannot set the socket buffer size higher than the kernel limit. It is recommended, therefore, to set the kernel limits for send and receive generously (512MB in this case), especially when testing 10s or 100s of Gbps rates. It is important to be sure to have enough RAM in the host.
```bash
$ sudo sysctl net.core.rmem_max=536870912
$ sudo sysctl net.core.wmem_max=536870912
```

Once the kernel limit is set, you can test with different buffer sizes (below that limit) on both send and receive side with different rates. Socket buffer tuning is independent of the selected optimizations.

## Send-side Optimizations (starting from v0.2.0)

- sendmmsg - takes advantage of [`sendmmsg()`](https://manpages.ubuntu.com/manpages/jammy/en/man2/sendmmsg.2.html) system call if available to send all buffers/packets of a single event with a single call, rather than `sendmsg()` used by default for every buffer. Available on Linux on any recent distribution. Makes one system call per event buffer. Generally 10%+ or more performant than the default implementation with no optimizations. Should be used any time it is available.
- liburing_send - if [`liburing`](https://unixism.net/loti/index.html) is installed and the Linux kernel is relatively recent (5.15.x and above), uses asynchronous calls to submit buffers/packets for sending. Maps file descriptors into the kernel to cut down on overhead. Uses a kernel polling thread to send outgoing fragments and makes no system calls. Generally 10%+ or more performant than the default implementation with no optimizations. Should be used when trying to reach the highest performance. May utilize more CPU through busy-waiting of the polling thread. 

See bin/e2sar_perf.cpp for examples on how to use this.

## Receive-side Optimizations (starting from v0.3.0)

- liburing_recv - if [`liburing`](https://unixism.net/loti/index.html) is installed and the Linux kernel is relatively recent (5.15.x and above), uses asynchronous calls to receive data. Maps buffer space and file descriptors into the kernel to cut down on overhead

See bin/e2sar_perf.cpp for examples on how to use this.

## CPU and memory pinning

- Both Segmenter and Reassembler allow to pin the entire process or individual threads to CPU cores. Cores should be selected from the NUMA node on which the network NIC is attached (can be determined using e.g. `lstopo` and `lscpu`).
- Both Segmenter and Reassembler allow forcing memory allocation from the NUMA node on which the network NIC is attached. The NUMA node can be determined from using `lstopo`. 
For examples of how to use this capability look at bin/e2sar_perf.cpp
