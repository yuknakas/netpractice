*This project has been created as part of the 42 curriculum by yuknakas.*

# Description
This **NetPractice** project is an introductionary project for networking at 42, aiming to teach fundamental concepts of computer networking.  
The project itself contains 10 simple levels tasking students to configure IP addresses, masks, and routing of simulated networks.  
The project's objective is to train students through practical experience with TCP/IP networking concepts and construct sufficient knowledge of adjacent ideas such as the OSI model and explain/demo them to peers in the project review stage.

# Instructions
To run the testing interface for NetPractice, take the following steps:
1. Download the NetPractice tgz file from the project page on the 42 Intranet
2. Extract the files into a directory of your choice with:
```
tar -xf example.tgz
```
3. Run the interface with the follwing command:
```
./run.sh
```
In the case that the interface does not start, you can take the following steps:
1. Launch the web server manually with:
```
python3 -m http.server 49242
```
2. Open the following address in your browser of choice
```
http://localhost:49242
```
If necessary, you may also use another port.

# Learning Outcomes
## OSI Model
- Declared by ISO as an attempt to standardize protocols for data communication
- While this standardization is not the most used today, the concept of separating data communication to layers remain as a strong foundation for learning networking  
```
The 7 layers (protocols) initally declared by ISO are the following:
7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. Data Link
1. Physical
```
Each layer is independent from one another and encapsulates the data by adding headers/trailers to it. Interfaces act to pass data between these layers.  

## TCP/IP Model
- Developed by the IETF, used by most modern computer networks, as is the "De Facto Standard"
- Consists of the following 4 layers, which correspond to the OSI layers as in the following table:

<style>
table {
    border-collapse: collapse;
    margin-left: auto;
    margin-right: auto;
    text-align: center;
}

table, td, th {
    border: 1px solid black;
}

td, th {
    padding: 6px;
}
</style>
<table>
	<tr>
		<td>OSI Model</td>
		<td>TCP/IP Model</td>
	</tr>
	<tr>
		<td>7. Application Layer</td>
		<td rowspan="3">4. Application Layer</td>
	</tr>
	<tr>
		<td>6. Presentation Layer</td>
	</tr>
	<tr>
		<td>5. Session Layer</td>
	</tr>
	<tr>
		<td>4. Transport Layer</td>
		<td>3. Transport Layer</td>
	</tr>
	<tr>
		<td>3. Network Layer</td>
		<td>2. Network Layer</td>
	</tr>
	<tr>
		<td>2. Data Link Layer</td>
		<td rowspan="2">4. Interface Layer</td>
	</tr>
	<tr>
		<td>1. Physical Layer</td>
	</tr>
</table>

## Switches - connecting devices within an network
In this section, "switch" refers to a layer 2 switch, as layer 2 switches are used in netpractice.  
- Used to communicate within an network. Unlike a hub which broadcasts all input which can lead to interference, switches apply several methods to prevent such issues
- Switches store information of which paths lead to an interface with which MAC addresses. When it recievs a packet from one of its paths directed towards and address, forwards the packet to only the desination port
- Some switches implement buffers, which temporarily store packet data in case of several packets directed to the same port is received simultaneously

## The IP Address
- The Internet Protocol Address (IP address) is a unique address assigned to interfaces connected to a computer network using the IP to communicate.
- The IP address is used to identify a network interface and includes the location information of the interface (which interface in which network)
- The IP address is made from 32 bits, with every 8 bit segmented into an octet
```
IP address:	  255   .  168   .   42   .   1
Binary:		11111111.10101000.00101010.00000001
```

## IPv4 vs. IPv6
- Different versions of the IP (version 4 vs. version 6), v4 uses 32 bits while v6 uses 128 bits, providing more available addresses
- The two versions are not interchangeable, and they do not work cross-version (eg. IPv4 and IPv6 do not communicate) unless a transition mechanism is used
- While IPv6 is a newer version, the older IPv4 is still in use, as older machines have interfaces with IPv4
- Newer products may have two interfaces, one for each version  
In NetPractice, IPv4 is used, as it is still the de facto standard of modern day data communication

## Masking
- The IP address can be separated into the "Network" section and the "Host" section
- The "Network" section specifies the network, while the "Host" specifies which interface in the network
- This used to be implemented by Classes, where 1-3 octets would be assigned as the Network section. However, this meant that there would often be an over-allocation of hosts since the number of hosts in an network would be powers of 256 (2^8)
- To resolve this, "sub-nets" were introduced, where part of the octet following the class section would also be used as the Network section  
**Now, the question comes: How do I know where is the Network section?**
- To resolve this, masking was introduced, which is another 32-bit array where the Network + Subnet section is all 1, and the host section is 0
```
Section:		Network + Subnet  |	Host
IP Address:	11111111.10101000.00101|010.00000001
Mask:		11111111.11111111.11111|000.00000000
Prefix-length: /20
```
- Instead of a binary mask, one can also represent this using Prefix-length, where one writes the number of bits used to represent the network + subnet section after a slash / (eg. /20)

## CIDR Notation
- The CIDR notation is a simple combination of the IP address and the prefix-length (eg. 255.168.42.1/20)

## Routers - connecting different networks
- Switches were used to connect information within the same network. Interfaces are not able to send data to a different network than it originally is in  
**So then, how do I connect different networks with each other?**
- The answer is using routers, but what makes them so special?
- Routers have multiple interfaces which are connected to different networks. It receives data from an interface connected to a network, and releases it from another interface connected to a different network, hence connecting data over different networks.

## Routing
- Routers connect different networks, but they also have to determine which interface to send data to, in order to pass the data to a network that is closer to its destination.
- This can be more complicated. Say the destination network of a packet is not directly connected to a router. In this case, the router that received this packet should send it to another router which is closer to the desination network.
- To do this, routers have routing tables, which store information of networks (the route), which router is connected to said network if applicable (next hop), metrics / cost (the distance to the network), and which interface to send the packet from.  
In dynamic routing, these tables are updated automatically using routing protocols.  
Netpractice uses static routing, which only needs the route and next hop.

## Default Gateway
- The router identifies which interface to send the data packet to through the following simplified steps:
1. Applies longest prefix matching, where the router searches the routing table for the longest matching prefix with the destination of the packet
2. Elsewise, uses the default gateway, one of the interfaces that is selected and sends the data there
3. Otherwise, drops the packet

## Special IP addresses to be aware of
- Host Portion all-zeros: IP address of the network itself, cannot be assigned to a specific interface
- Host Portion all-ones: IP address for broadcasting in the network (send to all interfaces in the network)
- All-zeros: reserved for default routing (0.0.0.0/0)
- 127.xxx.xxx.xxx: reserved for loopback / testing, cannot be used as a global IP address
- 10.0.0.0 ~ 10.255.255.255: reserved for private IP address, a global IP address does not run, free to use
- 172.16.0.0 ~ 172.31.255.255: same as above
- 192.168.0.0 ~ 192.168.255.255: same as above
- 169.254.0.0 ~ 169.254.255.255: APIPA (Automatic Private Internat Protocol Addressing). Used when DHCP server is unavailable/busy, used to stop unusual broadcasting. Only available in LAN.

## Bonus: NAT (Network Address Translation)
**WARNING**: NAT is not used in netpractice, but I have included it here as it is relavant to the knowledge of IP addresses  
**The IPv4 only has a bit above 4 billion addresses available, but there are obviously way more machines...**
- NAT (Network Address Translation) is used mainly in routers to allow machines in an network to use the same global IP address, while assigning each machine a private IP address which uses addresses that are reserved for private use.
- This allows many machines to share the same public IP address as long as they are in different networks, while allowing connection to the internet using only one public IP address
- Pros: Efficient allocation of limited resources, improved security and privacy as private IP is not shown to public, all hidden behind the same public IP
- Cons: Potential issues with translation may cause routing errors

# Resources
- [Amino E. (2010). *Sanpunkan Network Kisokouza* [3 Minute Network Basic Lecture], Tokyo: Gizyutsu-hyouronsya, inc.](https://www.bing.com/ck/a?!&&p=302bc5cacd11463cd708fb1982192637a255e1b2592ae9ad68bd3297915817c9JmltdHM9MTc4NTM2OTYwMA&ptn=3&ver=2&hsh=4&fclid=183c78a8-0cab-60ea-2980-6eb50dae6176&psq=%e4%b8%89%e5%88%86%e9%96%93%e3%83%8d%e3%83%83%e3%83%88%e3%83%af%e3%83%bc%e3%82%af%e5%9f%ba%e7%a4%8e%e8%ac%9b%e5%ba%a7&u=a1aHR0cHM6Ly9naWh5by5qcC9ib29rLzIwMTAvOTc4LTQtNzc0MS00MzczLTY)  
```
	1. OSI Model: Section 7
	2. TCP/IP Model: Section 10
	3. Switches: Section 13, 17
	4. The IP Address: Section 21
	5. IPv4 vs OPv6: Section 20
	6. Masking: Section 22, 23, 24
	7. CDIR Notation: Section 24
	8. Routers: Section 29
	9. Routing: Section 31, 32
	10. Default Gateway: Section 30
	12. NAT: Section 41
```
- [*IP Address* Wikipedia](https://en.wikipedia.org/wiki/IP_address)  
```
	4. The IP Address
```
- [*List of Reserved IP Addresses* Wikipedia](https://en.wikipedia.org/wiki/List_of_reserved_IP_addresses)
```
	11. Special IP addresses to be aware of
```

# Submission Details
This project requires 10 exported configuration files (one for each level: level1.json ... level10.json) to be stored in the root repository along with this README.md file.  
## Repository Structure
```
.
├── README.md
├── level1.json
├── level2.json
├── level3.json
├── level4.json
├── level5.json
├── level6.json
├── level7.json
├── level8.json
├── level9.json
└── level10.json
```
## AI Usage
AI was used to help the student understand the debug messages from the NetPractice interface. AI was also used as a tool to suggest any possible concerns with the README document.