# Address Resolution Protocol (ARP)

## What is ARP?
A protocol which maps IP addresses to physical MAC addresses on a local segment so devices can communicate with each other.

## Topology

<img src="/images/arp-topology.drawio.svg" alt="ARP topology" width="500">

## Step 1 

A ping was sent from PC1 (192.168.0.1) destined for PC2 (192.168.0.2), but this cannot be delivered because an ICMP ping request is encapsulated inside an IP header which is then further encapsulated inside an ethernet header. Inside an ethernet header there exists two fields: 

  1. source mac address: this will be assigned the MAC address of PC1 eth0 interface.
  2. destination mac address: this cannot be assigned because PC1 does not know PC2s MAC address.

The way in which PC1 determines that it does not know PC2 MAC address is by looking inside its ARP table, which is collection of IP addresses to MAC address mappings. 

Before sending the ARP, we can explicitly check PC1 and PC2 ARP tables:

{insert image of PC1 and PC2 arp cache table, forgot to screenshot}

Initially, PC1 and PC2 arp cache tables are empty... so what happens now?

## Step 2

After PC1 realises that it does not know PC2 MAC address, it determines that it needs to resolve this IP to MAC mapping through the ARP protocol.

An ARP request is sent from PC1:

<img src = "/images/PC1-arp.jpg" alt= "PC1 ethernet header for ARP" width="500">

The source address is PC1s MAC address but the destination address is FF:FF:FF:FF:FF:FF which is the Layer 2 broadcast address - this means that this frame is forwarded to all devices in the same broadcast domain.

When the switch receives this frame it checks the Layer 2 ethernet frame header and sees the Layer 2 broadcast address and then **forwards this frame out every interface, except for the ingress interface the frame was received on**- in this case the only active interface is ge-0/0/2.0 toward PC2. 

PC2 receives the interface and checks the ethernet frame field, it realises its a broadcast address and de-encapsulates the ethernet header and then notices that the ARP header contains its own IP address in the target IP address field:

<img src = "/images/PC2-arp-ip.png" alt= "PC2 check IP header" width="500">

It should be noted that the target mac address field within the ARP header is set to 00:00:00:00:00:00, which implies it is unknown.

Once PC2 receives this ARP request, it de-encapsulates the ethernet frame and processes the ARP header - it sees its own IP address in the 'target ip address' field, for it then replies with an ARP reply:

<img src = "/images/PC2-arp-reply.png" alt= "PC2 arp reply" width="500">

The sender MAC address field has been filled with PC2 MAC address for interface eth0, and the target MAC address is filled with PC1 MAC address. The ARP reply is sent using a layer 2 unicast address destined for PC1, the reason for this is PC2 can derive PC1's MAC address from the ARP request packet and use this information to forward the ARP reply.

## Step 3

At this point, PC1 will receive the ARP reply and update its ARP cache and be able to forward frames across the layer 2 segment. PC2 does not need to send an ARP request of its own because it can update its ARP table with the information it received from the ARP request from PC1 - both devices should now be able to communicate with each other over the local segment.

The screenshot below shows a sequence of ping request from PC1 and ping replies for PC2:

<img src = "/images/wireshark-ping.png" alt= "Wireshark Pings" width="600">



