*This project has been created as part of the 42 curriculum by qixu.*

# NetPractice

## Description

NetPractice is a networking exercise from the 42 curriculum. Its goal is to understand how TCP/IP addressing works by configuring small simulated networks so that they function properly.

The project consists of 10 levels. Each level shows a non-functioning network diagram made of hosts, switches, routers and sometimes the Internet, together with one or more goals such as "host A needs to communicate with host B". Some fields are fixed (shaded) and others can be edited. To complete a level, the editable fields must be filled in correctly:

- **IP addresses and subnet masks** of interfaces, so that devices connected to the same link or switch share a subnet, router interfaces do not overlap, and no interface uses a network address, a broadcast address or a duplicate IP.
- **Routing tables** of hosts and routers, so that every packet knows its next hop and communication works in both directions.

The networks are simulated in a web-based training interface; they are not real networks. The difficulty increases level by level, from two directly connected hosts to multiple routers connected to the Internet.

## Instructions

1. Download the archive attached to the project page on the intranet.
2. Extract it into any folder.
3. In that folder, run:

   ```sh
   ./run.sh
   ```

   This launches a local web server and opens the training interface in the default web browser.

### Solving the levels

1. On the welcome page, enter 42 login.
2. For each level, edit the values in unshaded fields to reach goals as stated on top of the page.
3. Click **Check again** to test the configuration. The logs at the bottom of the page explain why a goal fails.
4. When all goals are completed, click **Next level** button.

### Exporting configurations

Once finished a level, click **Get my config**. This downloads the configuration of the current level.

### Submission Details

10 exported configuration files (`level1.json` to `level10.json`, one per level) are placed at the root of the Git repository, together with this `README.md`.

## Resources

- [net practice tutorial](https://www.youtube.com/watch?v=HQUw0CfQWAM)
- [IP, TCP, DNS, HTTP](https://cs50.harvard.edu/x/weeks/8/)
- [subnet mask](https://www.youtube.com/watch?v=s_Ntt6eTn94)
- [general definitions](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.html)
- [cidr](https://www.digitalocean.com/community/tutorials/understanding-ip-addresses-subnets-and-cidr-notation-for-networking)
- [routing](https://www.cloudflare.com/learning/network-layer/what-is-routing)
- [dynamic routing](https://en.wikipedia.org/wiki/Dynamic_routing)
- [default gateway](https://www.geeksforgeeks.org/computer-networks/default-gateway-in-networking)
- [subnet table](https://www.rfc-editor.org/info/rfc1878/)

### Networking concepts studied

- **Address** - The unique number ID assigned to one host or interface in a network.
- **IP address** - An address used in order to uniquely identify a device on an IP network. An IPv4 address is a 32-bit number expressed as four decimal octets, for example 192.168.0.5. An IPv6 address is a 128-bit number expressed as eight groups of four hexadecimal digits.
- **Subnet** - A portion of a network that shares a particular subnet address.
- **Subnet mask** - A 32-bit combination used to describe which portion of an address refers to the subnet and which part refers to the host.
- **Interface** - A network connection.
- **CIDR(Classless Inter-Domain Routing)** - It expresses a network address and its prefix length in a single string.
- **Router** - A device that connects two or more packet-switched networks or subnetworks. It refers to internal routing tables to make decisions about how to route packets along network paths.
- **Routing Table** - A routing table records the paths that packets should take to reach every destination that the router is responsible for.
- **static routing** - A network administrator manually sets up static routing tables.
- **dynamic routing** - A process where a router can forward data via a different route for a given destination based on the current conditions of the communication circuits within a system.
- **Default gateway** - The node that forwards the packet from the source to other networks when there is no routing information about the destination i.e. host (or router) does not know where the destination is present.

### Use of AI

AI tools are used for explaining concepts(subnet masks, routers, gateways), generating exercises to consolidate understanding, deducting possible causes when stuck in level challenges and formatting this README file.
