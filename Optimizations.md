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

## Send errors and retransmission

Starting with v0.4.0 the Segmenter sets `IP_RECVERR` (`IPV6_RECVERR`) on its sockets on Linux. Without it Linux hides `ENOBUFS` on UDP sockets: when the sending host's device queue overflows, for example because a fabric with link-level flow control (Slingshot, PFC) pauses the NIC, `sendmsg()` reports success and the datagram is silently dropped. With it the failure is reported and counted. The Segmenter counts a datagram as sent only once the kernel has accepted it, see [statistics](APIs#inspecting-statistics-and-errors). `e2sar_perf` and `e2sar_ft` report all the counters at the end of a run, e.g.:

```
Completed, 2,250 packets sent, 18 errors, 750 packets unsent, 0 retries
```

By default a failed send is not retried: the datagram and the rest of its event are abandoned and counted in `unsentCnt`.

### Limited retransmission

Build E2SAR with `meson setup -Dretransmit=true build` (or `meson configure build -Dretransmit=true` for an existing build directory) to turn on limited retransmission:

- A datagram the kernel rejects with a transient error (`ENOBUFS`, `EAGAIN`, `EINTR`) is sent again, up to `maxSendRetries` times (default 20), with a fixed sleep of `retryBackoffUs` microseconds (default 200) between attempts. When the retries run out, the rest of the event is abandoned. Other errors (`ECONNREFUSED`, `EHOSTUNREACH`, `EMSGSIZE`, ...) are final.
- Only the datagram the kernel rejected is sent again, never one it accepted, so the receiver never gets duplicates.
- A send thread that is retrying holds its event. At most `maxInFlight` events (default: `numSendSockets`, i.e. one per send thread) are handed to the send threads at a time, so when the link stalls, events stay on the send queue, the queue fills up and `addToSendQueue()` returns `MemoryError` ("Send queue is temporarily full"). That is the producer's signal to slow down.

The settings are `SegmenterFlags` fields `maxSendRetries`, `retryBackoffUs` and `maxInFlight`, INI keys `data-plane.maxSendRetries`, `data-plane.retryBackoffUs` and `data-plane.maxInFlight`, and `e2sar_perf`/`e2sar_ft` options `--retries`, `--retry-backoff` and `--max-inflight`. They exist in every build; builds without retransmission ignore them and `e2sar_perf`/`e2sar_ft` print a warning if they are set. `Segmenter::retransmitEnabled()` tells whether retransmission was compiled in.

In v0.4.0 retransmission covers only the default `sendmsg` send path. With the `sendmmsg` or `liburing_send` optimizations failures are counted but not retried. With `liburing_send`, `msgCnt` counts datagrams submitted to the ring and failed completions only show up in `errCnt`.

### Tuning and limitations

- If `SO_SNDBUF` is smaller than what the transmit queue holds (`txqueuelen`), a blocking send waits for socket buffer space instead of the datagram being dropped at the device queue. Raising `txqueuelen` (`ip link set dev <if> txqueuelen <n>`) or lowering the send socket buffer (`--bufsize`, `sndSocketBufSize`) reduces `ENOBUFS`.
- Some drops stay invisible to the sender. `IP_RECVERR` surfaces only drops that the queueing discipline reports when the packet is queued: tail-drop queues such as `pfifo_fast` and `fq`'s per-flow limit. `fq_codel` and `sfq` drop an already queued packet and report success, and CoDel drops at dequeue are never reported. `tc -s qdisc show dev <if>` shows these drops.
- The retry budget, `maxSendRetries` × `retryBackoffUs` (4 ms by default), should cover how long the device queue can stay full, e.g. the longest expected link-level pause plus the time to drain the queue (a 1000-packet queue of 9000-byte frames drains in under 1 ms at 100 Gbps). When it runs out, the rest of the event is abandoned and counted in `errCnt`/`unsentCnt`. In a test bed with a 64 KB queue drained at 500 Mbit/s and 4 send threads competing for it, 5 datagrams in 35,400 exhausted the default budget. At 200 Mbit/s with 100 retries none did.
- `IP_RECVERR` is Linux-only. BSD-derived stacks such as macOS are expected to return `ENOBUFS` from the send call directly when the interface queue is full.
- `scripts/enobufs_testbed.sh` builds a test bed (a veth pair into a network namespace with a rate-limited `tbf` queue) that overflows the sender's device queue on purpose. It needs root or a `--privileged` container.

## Send-side Optimizations (starting from v0.2.0)

- sendmmsg - takes advantage of [`sendmmsg()`](https://manpages.ubuntu.com/manpages/jammy/en/man2/sendmmsg.2.html) system call if available to send all buffers/packets of a single event with a single call, rather than `sendmsg()` used by default for every buffer. Available on Linux on any recent distribution. Makes one system call per event buffer. Generally 10%+ or more performant than the default implementation with no optimizations. Should be used any time it is available.
- liburing_send - if [`liburing`](https://unixism.net/loti/index.html) is installed and the Linux kernel is relatively recent (5.15.x and above), uses asynchronous calls to submit buffers/packets for sending. Maps file descriptors into the kernel to cut down on overhead. Uses a kernel polling thread to send outgoing fragments and makes no system calls. Generally 10%+ or more performant than the default implementation with no optimizations. Should be used when trying to reach the highest performance. May utilize more CPU through busy-waiting of the polling thread. 

See bin/e2sar_perf.cpp for examples on how to use this.

## Receive-side Optimizations (starting from v0.3.0)

- recvmmsg - takes advantage of [`recvmmsg()`](https://manpages.ubuntu.com/manpages/jammy/en/man2/recvmmsg.2.html) system call to retrieve all received buffers, rather than using recvfrom for every one. Available on Linux on any recent distribution.

See bin/e2sar_perf.cpp for examples on how to use this.

## CPU and memory pinning

- Both Segmenter and Reassembler allow to pin the entire process or individual threads to CPU cores. Cores should be selected from the NUMA node on which the network NIC is attached (can be determined using e.g. `lstopo` and `lscpu`). 
- Both Segmenter and Reassembler allow forcing memory allocation from the NUMA node on which the network NIC is attached. The NUMA node can be determined from using `lstopo`. 
For examples of how to use this capability look at bin/e2sar_perf.cpp
