# E2SAR Binaries

## OS Packages

Pre-built .deb and .rpm packages for multiple distributions can be found [here](https://github.com/JeffersonLab/E2SAR/releases). Packages contain E2SAR include files, library, python bindings and binaries. In addition to assist with developing E2SAR, .deb and .rpm packages are provided containing just the dependencies for E2SAR called `e2sar-deps_<version>_amd64.deb` (these generally contain gRPC and Boost libraries of appropriate versions). All installs go under `/usr/local/`.

There is an `e2sar` conda package available, containing libraries, header files and the Python module. 

Finally there are docker images provided as `ibaldin/e2sar:latest` and `ibaldin/e2sar-dev:latest`. The former contains binaries, libraries, header files and the latter is targeted at developers. See the main [README](https://github.com/JeffersonLab/E2SAR/blob/main/README.md) file for details.

## Docker

The binaries are offered as part of a docker image available through DockerHub. To run e.g. `lbadm` from inside the container you can do something like this (in this example issuing a `version()` command):

```
$ docker run --rm --network host ibaldin/e2sar:latest lbadm --version -u "ejfats://udplbd@192.168.0.3:18347/" -v
```

You can also run `e2sar_perf` via docker to e.g. test your network.

## Conda

The binaries, headers and libraries are offered as a Conda package. You can `conda search -c ibaldin -i e2sar`, then `conda install -c ibaldin e2sar python=3.9`, then run python, `import e2sar_py`. You can run `e2sar_py.get_version()` to doublecheck which version you have. Also supported are Python 3.10, 3.11, 3.12 and 3.13.

Also comes packaged with conda is `e2sar` package - a more Pythonic implementation on top of `e2sar_py`. Do `import e2sar` to learn more about it or look at [examples](https://github.com/JeffersonLab/E2SAR/tree/main/src/python/e2sar/cli).

You may need to install additional channels if you get errors about missing channels:
```
$ conda config --add channels defaults
$ conda config --add channels conda-forge
```

Note that while the primary audience for Conda packaging are Python developers, the Conda package includes all the necessary files for C++ development under the appropriate environment `include/` and `lib/` directories.

## Linking with E2SAR
Once the debian packages are installed, the library can be liked using PkgConfig. The install path of the pkgconfig is `/usr/local/lib/x86_64-linux-gnu/pkgconfig/e2sar.pc`. PkgConfig should be able to resolve this by itself otherwise you can set the PKG_CONFIG_PATH as an environment variable or pass it to your build system. You would also need to link with Boost, Protobuf, Threads and GRPC. An example cmake config to link with E2SAR is given below.

```
project(E2SAR_ERSAP_SEGMENTOR CXX)
set(CMAKE_CXX_STANDARD 17)

find_package(Boost COMPONENTS system url thread chrono random program_options REQUIRED )

find_package(PkgConfig REQUIRED)
find_package(Threads REQUIRED)
find_program(PKG_CONFIG_EXECUTABLE pkg-config)
pkg_check_modules(E2SAR REQUIRED e2sar)
pkg_check_modules(GRPC REQUIRED grpc++)

add_library(e2sarSegmentor SHARED src/cpp/segmentor_actor.cpp )
target_link_libraries(e2sarSegmentor ${E2SAR_LIBRARIES}
${Boost_LIBRARIES} ${GRPC_LIBRARIES} ${Protobuf_LIBRARIES} Threads::Threads)

install(TARGETS ersapSegmentor DESTINATION "dest") 
```

## OS-specific instructions

Be sure to set your PATH to include `/usr/local/bin` and LD_LIBRARY_PATH to include `/usr/local/lib`. Similarly `/usr/local/include` should be on your include path when compiling:

```
$ export PATH=/usr/local/bin:$PATH
$ export LD_LIBRARY_PATH=/usr/local/lib
```

### Ubuntu 20.04

- Installation of Python3.10 is required:
```
$ sudo apt-get -yq update
$ sudo apt-get install -yq software-properties-common
$ sudo add-apt-repository -y ppa:deadsnakes/ppa
$ sudo apt-get -yq update
$ sudo apt-get -yq install python3.10
$ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.8 1
$ sudo update-alternatives --install /usr/bin/python3 python3 /usr/bin/python3.10 2
```

## Included binaries
### lbadm

A command-line utility for issuing control plane gRPC commands.
```
$ lbadm -h
E2SAR Version: 0.3.0a1
Command-line options:
  -h [ --help ]                         show this help message
  -l [ --lbname ] arg                   specify name of the load balancer
  -i [ --lbid ] arg                     override/provide id of the loadbalancer
  -a [ --address ] arg                  node IPv4/IPv6 address, can be used
                                        multiple times for 'reserve' call
  -d [ --duration ] arg (=02:00:00)     specify duration as '[hh[:mm[:ss]]]'
  -u [ --uri ] arg                      specify EJFAT_URI on the command-line
                                        instead of the environment variable
  -n [ --name ] arg                     specify node name for registration
  -p [ --port ] arg                     node starting listening port number
  -w [ --weight ] arg (=1)              node weight
  -c [ --count ] arg (=1)               node source count
  -s [ --session ] arg                  override/provide session id
  -q [ --queue ] arg (=0)               queue fill
  -t [ --ctrl ] arg (=0)                control signal value
  -r [ --ready ] arg (=1)               worker ready state (1 or 0)
  -o [ --root ] arg                     root cert for SSL communications
  -v [ --novalidate ]                   don't validate server certificate
                                        (conflicts with 'root')
  --minfactor arg (=0.5)                node min factor, multiplied with the
                                        number of slots that would be assigned
                                        evenly to determine min number of slots
                                        for example, 4 nodes with a minFactor
                                        of 0.5 = (512 slots / 4) * 0.5 = min 64
                                        slots
  --maxfactor arg (=2)                  multiplied with the number of slots
                                        that would be assigned evenly to
                                        determine max number of slots for
                                        example, 4 nodes with a maxFactor of 2
                                        = (512 slots / 4) * 2 = max 256 slots
                                        set to 0 to specify no maximum
  -6 [ --ipv6 ]                         force using IPv6 control plane address
                                        if URI specifies hostname (disables
                                        cert validation)
  -4 [ --ipv4 ]                         force using IPv4 control plane address
                                        if URI specifies hostname (disables
                                        cert validation)
  -e [ --export ]                       suppresses other messages and prints
                                        out 'export EJFAT_URI=<the new uri>'
                                        returned by the LB
  --keeplbhdr arg (=0)                  do not remove LB header (in 'register'
                                        call; defaults to false)
  --ipfam arg (=0)                      specify whether the LB should be dual
                                        stacked [0], ipv4 only [1] or ipv6 only
                                        (in 'reserve' call; defaults to 0)
  --lbpath arg (=/lb/1/*)               LB path (used for timeseries(e.g.,
                                        '/lb/1/*', '/lb/1/session/2/totalEvents
                                        Reassembled')
  --since arg (=1972-01-01T10:00:20.021Z)
                                        time stamp in the form of
                                        1972-01-01T10:00:20.021Z (starting
                                        point for timeseries)
  --csv arg (=timeseries.csv)           name of the file to save timeseries in
                                        CSV format (comma-separated)
  --total_events_recv arg (=0)          optional stats for 'state' command,
                                        defaults to 0
  --total_events_reassembled arg (=0)   optional stats for 'state' command,
                                        defaults to 0
  --total_events_reassembly_err arg (=0)
                                        optional stats for 'state' command,
                                        defaults to 0
  --total_events_dequeued arg (=0)      optional stats for 'state' command,
                                        defaults to 0
  --total_event_enqueue_err arg (=0)    optional stats for 'state' command,
                                        defaults to 0
  --total_bytes_recv arg (=0)           optional stats for 'state' command,
                                        defaults to 0
  --total_packets_recv arg (=0)         optional stats for 'state' command,
                                        defaults to 0
  --tokenname arg                       name for new token (used with
                                        'createtoken')
  --permission arg                      permission spec: RESOURCE_TYPE:RESOURCE
                                        _ID:PERMISSION_TYPE (e.g.,
                                        'ALL::READ_ONLY' or 'LOAD_BALANCER:lb1:
                                        UPDATE'), can be specified multiple
                                        times
  --tokenid arg                         token ID (numeric) or token string to
                                        target
  --reserve                             reserve a load balancer (-l, -a, -d
                                        required). Uses admin token.
  --free                                free a load balancer. Uses instance or
                                        admin token.
  --version                             report the version of the LB. Uses
                                        admin or instance token.
  --register                            register a worker (-n, -p, -w, -c
                                        required; either use -a to specify
                                        receive address, or auto-detection will
                                        register incoming interface address),
                                        note you must use 'state' within 10
                                        seconds or worker is deregistered. Uses
                                        instance or admin token.
  --deregister                          deregister worker. Uses instance or
                                        session token.
  --status                              get and print LB status. Uses admin or
                                        instance token.
  --state                               send worker state update (must be done
                                        within 10 sec of registration) (-q, -c,
                                        -r required). Uses session token.
  --overview                            return metadata and status information
                                        on all registered load balancers. Uses
                                        admin token.
  --addsenders                          add 'safe' sender IP addresses to CP
                                        (use one or more -a to specify
                                        addresses, if none are specified
                                        auto-detection is used to determine
                                        outgoing interface address). Uses
                                        instance token.
  --removesenders                       remove 'safe' sender IP addresses from
                                        CP (use one or more -a to specify
                                        addresses, if none are specified
                                        auto-detection is used to determine
                                        outgoing interface address). Uses
                                        instance token.
  --timeseries                          return requested timeseries based on a
                                        path (e.g., '/lb/1/*',
                                        '/lb/1/session/2/totalEventsReassembled
                                        ')
  --createtoken                         create a new delegated token
                                        (--tokenname, --permission required).
                                        Uses admin token.
  --listtokenpermissions                list all permissions for a token
                                        (--tokenid required). Uses admin token.
  --listchildtokens                     list all child tokens of a parent
                                        (--tokenid required). Uses admin token.
  --revoketoken                         revoke a token and all its children
                                        (--tokenid required). Uses admin token.
```

### lbmon

A command-line utility to monitor a particular instance of load balancer.
```
$ ./build/bin/lbmon -h   
E2SAR Version: 0.1.2
Command-line options:
  -h [ --help ]         EJFAT LB MonitorThis tool can be used to either check 
                        the status of a reserved LB with an instance tokenor to
                        check the overview of the LB with an admin tokenIf lbid
                        is specified in EJFAT_URI/argument, it will default to 
                        status of LBEJFAT_URI must be specified in this format 
                        ejfat[s]://<token>@<cp name or ip>:<cp port>/lb/<lbid>
  -i [ --lbid ] arg     specify id of the loadbalancer as issued by reserve 
                        call instead of using what is in EJFAT_URI
  -o [ --root ] arg     root cert for SSL communications
  -v [ --novalidate ]   don't validate server certificate (conflicts with 
                        'root')
  -6 [ --ipv6 ]         prefer IPv6 control plane address if URI specifies 
                        hostname (disables cert validation)
  -4 [ --ipv4 ]         prefer IPv4 control plane address if URI specifies 
                        hostname (disables cert validation)
  -u [ --uri ] arg      specify EJFAT_URI on the command-line instead of the 
                        environment variable
  -t [ --time ] arg     specify refresh time in ms (default is 5000ms)
```

### e2sar_perf

A command-line performance testing utility, somehwat similar to iperf, but specific to E2SAR.

Setting `--mtu 0` turns on MTU auto-detection. Setting `--autoip` turns on automatic IP address detection (send or receive). 

Option `-deq` controls the number of threads that take events off receive queue. Option `--sockets` controls the number of send sockets and send threads (one per socket). Option `--threads` controls the number of receive threads and receive ports open.

Send rate shaping: use `--rateGbps` to specify the sending rate as a floating point in Gbps. The `--smooth` option is intended for low speeds (under 5Gbps) and doesn't work with optimizations turned on. When a transmit rate is specified via `--rateGbps`, this option inserts busy waits between each sent frame, thus smoothing out the transmission of large events and avoiding large bursts. Without it the rate shaping is done on a per-event basis, potentially creating bursts as large as a single event. 

Send errors: at the end of a send run `e2sar_perf` prints `Completed, <N> packets sent, <E> errors, <U> packets unsent, <R> retries`. Packets sent are the ones the kernel accepted, unsent are the ones it never accepted (a failed packet plus the rest of its event). It also prints how many events found the send queue full and had to wait (backpressure). Builds with `-Dretransmit=true` retry packets rejected with `ENOBUFS` and similar transient errors on the default send path, tuned with `--retries`, `--retry-backoff` and `--max-inflight`; other builds ignore these options with a warning. See [Send errors and retransmission](Optimizations#send-errors-and-retransmission).

```
$ e2sar_perf -h 
E2SAR Version:                 0.2.2a1
E2SAR Available Optimizations: none
Command-line options:
  -h [ --help ]                   show this help message
  -s [ --send ]                   send traffic
  -r [ --recv ]                   receive traffic
  -l [ --length ] arg (=1048576)  event buffer length (defaults to 1024^2) [s]
  -u [ --uri ] arg                specify EJFAT_URI on the command-line instead
                                  of the environment variable
  -n [ --num ] arg (=10)          number of event buffers to send (defaults to 
                                  10) [s]
  -e [ --enum ] arg (=0)          starting event number (defaults to 0) [s]
  -m [ --mtu ] arg (=1500)        MTU (default 1500) [s]
  --src arg (=1234)               Event source (default 1234) [s]
  --dataid arg (=4321)            Data id (default 4321) [s]
  --threads arg (=1)              number of receive threads (defaults to 1) [r]
  --sockets arg (=4)              number of send sockets (defaults to 4) [r]
  --rate arg (=1)                 send rate in Gbps (defaults to 1.0, negative 
                                  value means no limit)
  -p [ --period ] arg (=1000)     receive side reporting thread sleep period in
                                  ms (defaults to 1000) [r]
  -b [ --bufsize ] arg (=3145728) send or receive socket buffer size (default 
                                  to 3MB)
  -d [ --duration ] arg (=0)      duration for receiver to run for (defaults to
                                  0 - until Ctrl-C is pressed)[s]
  -c [ --withcp ]                 enable control plane interactions
  -i [ --ini ] arg                INI file to initialize SegmenterFlags [s] or 
                                  ReassemblerFlags [r]. Values found in the 
                                  file override --withcp, --mtu, --sockets, 
                                  --novalidate, --ip[46] and --bufsize
  --ip arg                        IP address (IPv4 or IPv6) from which sender 
                                  sends from or on which receiver listens 
                                  (conflicts with --autoip) [s,r]
  --port arg (=10000)             Starting UDP port number on which receiver 
                                  listens. Defaults to 10000. [r] 
  -6 [ --ipv6 ]                   force using IPv6 control plane address if URI
                                  specifies hostname (disables cert validation)
                                  [s,r]
  -4 [ --ipv4 ]                   force using IPv4 control plane address if URI
                                  specifies hostname (disables cert validation)
                                  [s,r]
  -v [ --novalidate ]             don't validate server certificate [s,r]
  --autoip                        auto-detect dataplane outgoing ip address 
                                  (conflicts with --ip; doesn't work for 
                                  reassembler in back-to-back testing) [s,r]
  --deq arg (=1)                  number of event dequeue threads in receiver 
                                  (defaults to 1) [r]
  --cores arg                     optional list of cores to bind sender or 
                                  receiver threads to; number of receiver 
                                  threads is equal to the number of cores [s,r]
  -o [ --optimize ] arg           a list of optimizations to turn on [s]
  --numa arg (=-1)                bind all memory allocation to this NUMA node 
                                  (if >= 0) [s,r]
  --syncv6                        use IPv6 sync address (default is IPv4 
                                  regardless of dataplane family) [s]
  --smooth                        use smooth shaping in the sender (only works 
                                  without optimizations and at low sub 3-5Gbps 
                                  rates!) [s]
  --timeout arg (=500)            event timeout on reassembly in MS [r]
  --retries arg (=20)             times a datagram rejected by the kernel 
                                  (e.g. ENOBUFS) is sent again before its event
                                  is abandoned (only with -Dretransmit=true 
                                  builds and without sendmmsg/liburing_send) [s]
  --retry-backoff arg (=200)      sleep between send retries in microseconds 
                                  (only with -Dretransmit=true builds) [s]
  --max-inflight arg (=0)         most events handed to the send threads at a 
                                  time, 0 means one per send socket (only with 
                                  -Dretransmit=true builds) [s]


A trivial loopback invocation sending 10 1MB events at 1Gbps looks like this
(start the receiver first, stop it with Ctrl-C when done):
Receiver: e2sar_perf --ip '127.0.0.1' -r -u 'ejfat://token@127.0.0.1:18020/lb/36?data=127.0.0.1:10000-10000'
Sender:   e2sar_perf --ip '127.0.0.1' -s -u 'ejfat://token@127.0.0.1:18020/lb/36?data=127.0.0.1:10000-10000' --rate 1

For back-to-back testing with multiple receiver threads (e.g. 4), craft the data port range to match:
Receiver: e2sar_perf --ip '127.0.0.1' -r --threads 4 --port 10000 -u 'ejfat://token@127.0.0.1:18020/lb/36?data=127.0.0.1:10000-10003'
Sender:   e2sar_perf --ip '127.0.0.1' -s --sockets 4 -u 'ejfat://token@127.0.0.1:18020/lb/36?data=127.0.0.1:10000-10003' --rate 1
```

### e2sar_ft

An EJFAT-based file transfer utility. Reads a set of files and transfers them as individual events (so each file is transported in its entirety to some waiting worker node). Files can be specified by path with an optional extension or by globbing, e.g. `--path /my/file/path --extension hdf` or `--path /my/file/path/*.hdf`, but you need to keep in mind the latter doesn't work when invoking from Docker (globbing is done by the shell before Docker is invoked) and there are limits to the command line length. If the path is the last parameter on the command line the option name `--path` can be omitted. Multiple space-separated paths can be specified. Option `--recurse` forces search through subdirectores of the provided paths.

Setting `--mtu 0` turns on MTU auto-detection. Setting `--autoip` turns on automatic IP address detection (send or receive).

Options `--enq` and `--deq` control the number of threads that add new events to the send queue and take events off receive queue, respectively.

When transferring large files especially at low speeds it is important to set the reassembly timeout `--timeout` option correctly. A 300MB file takes 2.5 seconds to transit at 1Gbps, so the timeout must be set to 2.5 seconds (2500ms) or more. The default is 500ms. 

Send rate shaping: use `--rateGbps` to specify the sending rate as a floating point in Gbps. The `--smooth` option is intended for low speeds (under 5Gbps) and doesn't work with optimizations turned on. When a transmit rate is specified via `--rateGbps`, this option inserts busy waits between each sent frame, thus smoothing out the transmission of large files and avoiding large bursts. Without it the rate shaping is done on a per-event basis, potentially creating bursts as large as a single event. 

Send errors: the sender reports frames sent, errors, unsent frames and retries at the end. Options `--retries`, `--retry-backoff` and `--max-inflight` work as in `e2sar_perf` and only take effect in builds with `-Dretransmit=true`. See [Send errors and retransmission](Optimizations#send-errors-and-retransmission).

```
$ e2sar_ft -h
E2SAR Version:                 0.2.2a1
E2SAR Available Optimizations: none
Command-line options:
  -h [ --help ]                   show this help message
  -s [ --send ]                   send files
  -r [ --recv ]                   receive receive files
  -u [ --uri ] arg                specify EJFAT_URI on the command-line instead
                                  of the environment variable
  -m [ --mtu ] arg (=1500)        MTU (default 1500) [s]
  --threads arg (=1)              number of receive threads (defaults to 1) [r]
  --sockets arg (=4)              number of send sockets (defaults to 4) [r]
  --rate arg (=1)                 send rate in Gbps (defaults to 1.0, negative 
                                  value means no limit)
  --src arg (=1234)               Event source (default 1234) [s]
  --dataid arg (=4321)            Data id (default 4321) [s]
  -c [ --withcp ]                 enable control plane interactions
  -b [ --bufsize ] arg (=3145728) send or receive socket buffer size (default 
                                  to 3MB)
  --ip arg                        IP address (IPv4 or IPv6) from which sender 
                                  sends from or on which receiver listens 
                                  (conflicts with --autoip) [s,r]
  --port arg (=10000)             Starting UDP port number on which receiver 
                                  listens. Defaults to 10000. [r] 
  -6 [ --ipv6 ]                   force using IPv6 control plane address if URI
                                  specifies hostname (disables cert validation)
                                  [s,r]
  -4 [ --ipv4 ]                   force using IPv4 control plane address if URI
                                  specifies hostname (disables cert validation)
                                  [s,r]
  -v [ --novalidate ]             don't validate server certificate [s,r]
  --autoip                        auto-detect dataplane outgoing ip address 
                                  (conflicts with --ip; doesn't work for 
                                  reassembler in back-to-back testing) [s,r]
  --cores arg                     optional list of cores to bind sender or 
                                  receiver threads to; number of receiver 
                                  threads is equal to the number of cores [s,r]
  -o [ --optimize ] arg           a list of optimizations to turn on [s]
  --numa arg (=-1)                bind all memory allocation to this NUMA node 
                                  (if >= 0) [s,r]
  -p [ --path ] arg               path containing the files need to be sent or 
                                  to save to. For send more than one can be 
                                  specified, for receive only the first path is
                                  used. Files can be narrowed down by extension
                                  [s]
  -e [ --extension ] arg          extension of the files on the path that need 
                                  to be sent or created [s,r]
  --deq arg (=1)                  number of dequeue threads in receiver writing
                                  files (defaults to 1) [r]
  --enq arg (=1)                  number of enqueue threads in sender reading 
                                  files (defaults to 1) [s]
  --recurse                       recurse into specified directories looking 
                                  for files [s]
  --prefix arg (=e2sar_out)       prefix of the files to create [r]
  --smooth                        use smooth shaping in the sender (only works 
                                  without optimizations and at low sub 3-5Gbps 
                                  rates!) [s]
  --timeout arg (=500)            event timeout on reassembly in MS [r]
  --retries arg (=20)             times a datagram rejected by the kernel 
                                  (e.g. ENOBUFS) is sent again before its event
                                  is abandoned (only with -Dretransmit=true 
                                  builds and without sendmmsg/liburing_send) [s]
  --retry-backoff arg (=200)      sleep between send retries in microseconds 
                                  (only with -Dretransmit=true builds) [s]
  --max-inflight arg (=0)         most events handed to the send threads at a 
                                  time, 0 means one per send socket (only with 
                                  -Dretransmit=true builds) [s]

File paths to traverse can be specified as a space-separated list. Globbing can be used as well
keeping in mind the length of the command line is limited
Send examples:
 $ e2sar_ft -s -u 'ejfats://token@ctrl-plane:18347/lb/5?sync=<sync-ipv4>:<port>&data=<data-ipv4>:<min>-<max>' --withcp --extension root /path/to/root/
e2sar_ft -s -u 'ejfats://token@ctrl-plane:18347/lb/5?sync=<sync-ipv4>:<port>&data=<data-ipv4>:<min>-<max>' --withcp /path/to/root/*.root
e2sar_ft -s -u 'ejfats://token@ctrl-plane:18347/lb/5?sync=<sync-ipv4>:<port>&data=<data-ipv4>:<min>-<max>' --withcp --extension root --recurse /path/to/root/
Receive examples:
 e2sar_ft -r -u 'ejfats://token@ctrl-plane:18347/lb/5?sync=<sync-ipv4>:<port>&data=<data-ipv4>:<min>-<max>' --withcp --extension root /path/to/save
```

### snifgen

A scapy script that can generate and listen for dataplane and sync control plane UDP messages. It can listen/generate sync UDP packets, data plane UDP packets with LB+RE headers and dataplane with only RE headers and arbitrary payloads:
```bash
$ ./snifgen.py -h 
usage: snifgen.py [-h] (-l | -g | -a) [-p PORT] [-y SYNCPORT] [-n NPORTS] [-c COUNT] [--ip IP] [--show] [--entropy ENTROPY] [--event EVENT] [--rate RATE] [--dataid DATAID] [--srcid SRCID] [--mtu MTU] [--pld PLD]
                  [--iface IFACE] [-f FILE] (--sync | --lbre | --re | --lbresync)

options:
  -h, --help            show this help message and exit
  -l, --listen          listen for incoming packets and try to parse and validate them
  -g, --generate        generate new packets of specific types
  -a, --parse           parse a pcap file. The recommended way to capture is something like this 'sudo tcpdump -s 200 -tttt -i enp7s0 udp \( dst port 19522 or dst port 19523 \) -w e2sar.pcap'
  -p PORT, --port PORT  UDP data port (only port for --lbre, starting port for --re)
  -y SYNCPORT, --syncport SYNCPORT
                        UDP sync port
  -n NPORTS, --nports NPORTS
                        number of ports starting with -p to listen on for --re
  -c COUNT, --count COUNT
                        number of events (if pld larger than mtu, otherwise packets) to generate or expect or parse
  --ip IP               IP address to which to send the packet(s) or listen from
  --show                only show the packet without sending it (with -g)
  --entropy ENTROPY     entropy value for LB+RE packet
  --event EVENT         event number for sync, LB+RE and RE packet
  --rate RATE           event rate in Hz for Sync packet
  --dataid DATAID       data id for RE packet
  --srcid SRCID         source id for Sync packet
  --mtu MTU             set the MTU length, so LB+RE and RE packets can be fragmented.
  --pld PLD             payload for LB+RE or RE packets. May be broken up if MTU size insufficient
  --iface IFACE         which interface should we listen on (defaults to all)
  -f FILE, --file FILE  pcap file name to parse
  --sync                listen for, parse or generate Sync packets
  --lbre                listen for, parse or generate packets with LB+RE header
  --re                  listen for, parse or generate packets with just the RE header
  --lbresync            listen for or parse LB+RE and Sync packets
```

Typical uses may include (note the scripts have sane defaults for everything, but can be overridden with command line):

Generate a LB+RE header packet with a specific payload. Only show it without sending (doesn't need root privilege)
```bash
$ ./snifgen.py -g --lbre --pld "this is payload" --show -c 1 
```
Generate and send a LB+RE header packet to 192.168.100.10 with a specific payload. Use default MTU of 1500.
```bash
$ ./snifgen.py -g --lbre --pld "this is payload" --ip "192.168.100.10" -c 1 
```
Generate and send a RE header packet to 192.168.100.10 with a specific payload. Use MTU of 50.
```bash
$ ./snifgen.py -g --re --pld "this is payload" --ip "192.168.100.10" --mtu 50 -c 1 
```
Listen for 10 Sync packets sent to port 18347 then exit.
```bash
$ ./snifgen -l -p 18347 -c 10 --sync
```
Listen for 10 Sync packets sent to 192.168.100.10 port 18347 then exit.
```bash
$ ./snifgen -l -p 18347 -c 10 --ip "192.168.100.10" --sync
```
Parse PCAP file of the sender including both LBRE and Sync packets (LB packets sent to port 19522, Sync packets sent to port 19522, parse all available events `-c 0`):
```bash
$ ./snifgen.py --parse --lbresync --file e2sar-sender-with-sync.pcap --port 19522 --syncport 19010 -c 0 > e2sar-sender-parsed-v2.txt
```
Parse PCAP file for RE packets, produced on a worker listening on 4 ports starting from 10000:
```bash
$ ./snifgen.py --parse --re --file e2sar-worker3.pcap --port 10000 --nports 4 -c 0 > e2sar-worker3-parsed.txt
```
Parse PCAP file for RE packets, produced on a worker listening on 4 ports starting from 10000 when the parser is unable to validate packets for some reason (this will print the header values as they are):
```bash
$ ./snifgen.py --parse --re --file e2sar-worker3.pcap --port 10000 --nports 4 -c 0 --novalidate > e2sar-worker3-parsed.txt
```
