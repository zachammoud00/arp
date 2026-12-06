# Address Resolution Protocol (ARP)

## What is ARP?
A protocol which maps IP addresses to physical MAC addresses on a local network so devices can send Layer 2 frames to each other.

## Topology

<img src="/images/arp-topology.drawio.svg" alt="ARP topology" width="500">

## Step 1 

A ping was sent from PC1 (192.168.0.1) destined for PC2 (192.168.0.2), but this cannot be delivered because an ICMP ping request is encapsulated inside an IP header which is then further encapsulated inside an ethernet header. Inside an ethernet header there exists two fields: 

  1. source mac address: this will be assigned the MAC address of PC1 eth0 interface.
  2. destination mac address: this cannot be assigned because PC1 does not know PC2 MAC address.

The way in which PC1 determines that it does not know PC2 MAC address is by looking inside its ARP cache table, which is just a mapping of IP addresses to MAC addresses. 

Before sending the ARP, we can explicitly check PC1 and PC2 ARP cache tables:

{insert image of PC1 and PC2 arp cache table, forgot to screenshot}

... What happens now?

## Step 2

After PC1 realises that it does not know PC2 MAC address, it determines that it needs to resolve this IP to MAC mapping through the ARP protocol.

An ARP request is sent from PC1:





{insert image here at later date, forgot to screenshot}

