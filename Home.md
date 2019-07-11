Welcome to a BFD_analytics wiki! ... these are notes

after spending time, looking at the BFD echo pcap referenced below, i can see why this traffic stays mostly on the DATA PLANE.  i don't think many CONTROL PLANE resources are used to execute the BFD protocol.

in regards to recovering BFD and BFD echo timing from a pcap ... 
because the BFD transmit packet's SOURCE and DESTINATION IPs are the same, it's helpful to parse the two packets, recover the SOURCE and DESTINATION MACs in the ETHERNET frame with some code:
1.   00:16:46:8a:18:08
2.   00:07:0e:11:a4:b4

if i were to request a lab or production BFD capture, would be careful of the BFD mode and the configuration used _echo_

i don't think an _echo_ delta time calculation, would be too expensive, and this delta result could be pushed to a destination IP in a BFD UDP packet for a BIG DATA ANALYTICS machine to pick-up for analysis and storage use-cases
 
# A TWO ROUTER BFD ECHO VIEW - wireshark view and download #

[WIRESHARK view of a BFD echo packets](https://www.cloudshark.org/captures/ada0ef51d5f5)

`BFD-capture.pcap`

python / scapy code can be replicated, to create N router, echo timing dataset, e.g.

## the DELTA dataset is the echo time, down and back timing ##
currently assuming this timing is a function of, DATA PLANE busy and the link busy, between the two routers

![DELTA](https://github.com/jearlcalkins/BFD_analytics/blob/master/images/BFD_delta.png)

## the JITTER dataset is also a measure of how periodic a router can send a BFD ##
currently assuming the inability to reliably send is a function of, DATA PLANE and link busy.  

![JITTER](https://github.com/jearlcalkins/BFD_analytics/blob/master/images/BFD_jitter.png)

## the timing dataset will look like this: ##

`router_IP router_mac_sender router_mac_echoer ts delta jitter
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809717.166694 0.000010014 0.000000000
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809717.209673 0.000011921 0.000000000
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809717.394582 0.000010014 0.227888107
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809717.493521 0.000009060 0.283850908
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809717.6944 0.000010967 0.299817085
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809717.745367 0.000010967 0.251844168
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809717.990242 0.000009060 0.295843840
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809718.045204 0.000006914 0.299840927
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809718.227092 0.000009060 0.236850023
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809718.302043 0.000987053 0.255858898
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809718.506954 0.000010014 0.279860973
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809718.580914 0.000010014 0.279848099
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809718.742774 0.000010967 0.235819101
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809718.821731 0.000984192 0.239842892
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809718.982683 0.000009060 0.239910841
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809719.073629 0.000007868 0.252874136
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809719.242541 0.000010014 0.259857178
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809719.341451 0.000010967 0.267818928
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809719.526367 0.000010014 0.283825874
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809719.589342 0.000010014 0.247892141
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809719.806223 0.000010014 0.279855967
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809719.87316 0.000009775 0.283818007
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809720.059072 0.000009060 0.252850056
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809720.145002 0.000009775 0.271842003
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809720.322927 0.000010014 0.263854027
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809720.409851 0.000998974 0.263859987
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809720.602757 0.000010014 0.279829979
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809720.649712 0.000998974 0.239861012
10.10.10.2 00:07:0e:11:a4:b4 00:16:46:8a:18:08 1393809720.850625 0.000009060 0.247869015
10.10.10.1 00:16:46:8a:18:08 00:07:0e:11:a4:b4 1393809720.893558 0.000010967 0.244833946`
