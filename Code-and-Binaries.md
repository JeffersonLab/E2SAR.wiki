# E2SAR Binaries

## lbadm

A command-line utility for issuing control plane gRPC commands.

## lbmon

A command-line utility to monitor a particular instance of load balancer.

## snifgen

A scapy script that can generate and listen for dataplane and sync control plane UDP messages. It can listen/generate sync packages, data plane with LB+RE headers and dataplane with only RE headers:
```bash
$ ./snifgen.py -h 
usage: snifgen.py [-h] (-l | -g) [-p PORT] [-c COUNT] [--ip IP] [--show] [--entropy ENTROPY] [--event EVENT] [--rate RATE] [--dataid DATAID] [--srcid SRCID] [--mtu MTU] [--pld PLD] [--iface IFACE] (--sync | --lbre | --re)

options:
  -h, --help            show this help message and exit
  -l, --listen          listen for incoming packets and try to parse and validate them
  -g, --generate        generate new packets of specific types
  -p PORT, --port PORT  UDP port (for -l and -g)
  -c COUNT, --count COUNT
                        number of packet streams (if pld larger than mtu, otherwise packets) to generate or expect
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
  --sync                listen for or generate sync packets
  --lbre                listen for or generate packets with LB+RE header
  --re                  listen for or generate packets with just the RE header
```