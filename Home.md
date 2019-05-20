Welcome to a BFD_analytics wiki!

after spending time, looking at this BFD echo pcap, can see why this traffic stays on the DATA PLANE.  because the BFD transmit packet's SOURCE and DESTINATION IPs are the same, it's helpful to parse the two packets, recover the SOURCE and DESTINATION MACs in the ETHERNET frame with some code:
  a. 00:16:46:8a:18:08
  b. 00:07:0e:11:a4:b4
in order to determine which is the BFD sent or the BFD echo packet

# A TWO ROUTER BFD ECHO VIEW - wireshark view and download #

[WIRESHARK view of a BFD echo packets](https://www.cloudshark.org/captures/ada0ef51d5f5)

`BFD-capture.pcap`

python / scapy code in progress to create N router, echo timing dataset, e.g.

## timing dataset will look like this, and go here: ##
`epoch_timestamp, initiating_router, echoing_router, delta_microseconds`

## clone this wiki, when the python / scapy code is out there ##
code is NOT yet out there
