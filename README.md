*This project has been created as part of the 42 curriculum by yuknakas*

# Description
This **NetPractice** project is a introductionary project for networking at 42, aiming to teach fundamental concepts of computer networking.  
The project itself contains 10 simple levels tasking students to configure IP adresses, masks, and routing of simulated networks.  
The project's objective is to train students through practical experience with TCP/IP networking concepts and construct sufficient knowledge of adjacent ideas such as the OSI model and explain/demo them to peers in the project review stage.

# Instruction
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
- Declared by ISO as an attempt to standarize protocols for data communication
- While this standarization itself fails, the concept of separating data communication to layers remain as a strong foundation
The 7 layers (protocols) initally declared by ISO are the following:
7. Application
6. Presentation
5. Session
4. Transport
3. Network
2. Data Link
1. Physical
Each layer is independent from one another and encapsules the data by adding headers/trailers to it. Interfaces act to pass data between these layers.

## Switches - connecting devices within an internet
- Used to communicate within an internet. Unlike a hub which broadcasts all input which can lead to interference, switches applies several methods to prevent such issues.
- Switches store information of which paths lead to an interface with which addresses. When it recievs an input from one of its paths directed towards and address, it blocks off other paths from communicating with that temporally.
- Any other data communication attempted towards said path would be stored in a buffer until it is full, which then the switch will request the source to stop sending data.

## TCP/IP Model
- Came out after the OSI model, used in modern day
- Made by 4 layers, with Layer 3: transport being handled by TCP (transition control protocol) and Layer 2: Internet being handled by IP (Internet Protocol)

## IPv4 vs. IPv6
- Different versions of the IP (version 4 vs. version 6), v4 uses 32 bits while v6 used 128 bits, providing more available addresses
- The two versions are not interchangable, and they do not work cross-version (eg. IPv4 and IPv6 do not communicate)
- While IPv6 is a newer version, the older IPv4 is still widely uses, especially in older machines
- Newer products may have two interfaces, one for each version
In NetPractice, IPv4 is used, as it is stil the standard of modern day data communication

## The IP Address
- Unlike a MAC address which is unique to an interface, the IP address changes as the machine enters different networks
- The IP address is made from 32 bits, with every 8 bit segmented into a quatet
```
IP address:	  255   .  168   .   42   .   1
Binary:		11111111.10101000.00101010.00000001
```

## Masking
- The IP address can be separated into the "Internet" section and the "Host" section
- The "Internet" section specifies the internet, while the "Host" specifies which interface in the internet
- This used to be implemented by Classes, where 1~3 quatets would be assigned as the internet section. However, this meant that there would often be an over-allocation of hosts since the number of hosts in an internet would by powers of 256 (2^8)
- To resolve this, "sub-nets" were introduced, where part of the quatet would also be used as the internet section
**Now, the question comes: How do I know till where is the internet section?**
- To resolve this, masking was introduced, which is another 32-bit array where the internet + subnet section is all 1, and the host section is 0
```
Section:		Internet + Subnet  |	Host
IP Address:	11111111.10101000.00101|010.00000001
Mask:		11111111.11111111.11111|000.00000000
Prefix-length: \20
```
- Instead of a binary mask, one can also represent this using Prefix-length, where one writes the number of bits used to represent the internet + subnet section after a backslash \ (eg. \20)

## CDIR Notation
- The CDIR notation is a simple combination of the IP address and the prefix-length (eg. 255.168.42.1\20)

## Routers - connecting different internets
- Switches were used to connect information within the same internet. Interfaces are not able to sent data to a different internet than it originally is in.
**So then, how do I connect different internets with each other?**
- The answer is using routers, but what makes them so special?
- Routers have multiple interfaces which are connected to different networks. It recieves data from interface A connected to network X, and releases it from interface B connected to network Y, hence connecting data over different internets.

## Routing
- Routers connect different networks, but they also have to determine which interface to send data to, in order to pass the data to a internet that is closer to its destination.
- This can be more complicated, as if when you want to pass data like A -> R1 -> B -> R2 -> C , Router1 R1 would have to figure out where to pass the data to when its destination is C. Internet C is not in R1's immediate field of view, so it would have to store that Internet C is connected to a router which R1 can connect to via Internet B.

## Default Gateway
- The router identifies which interface to send the data packet to through the following simplified steps:
1. Checks if one of its own interfaces shares the internet section of the IP with the destination IP's internet section
2. If not, checks if the destination IP's internet section is stored in the routing table
3. Elsewise, resorts to the default gateway, one of the interfaces that is selected and sends the data there

## Special IP addresses to be aware of
- Host Portion all-zeros: IP address of the network itself, cannot be assigned to a specific interface
- Host Portion all-ones: IP address for broadcasing in the network (send to all interfaces in the network)
- All-zeros: reserved for default routing
- 127.xxx.xxx.xxx: reserved for loopback / testing, cannot be used as internet
- 10.0.0.0 ~ 10.255.255.255: reserved fpr private IP address, internet does not run, free to use
- 172.16.0.0 ~ 172.31.255.255: same as above
- 192.168.0.0 ~ 192.168.255.255: same as above
- 169.254.0.0 ~ 189.254.255.255: APIPA (Automatic Private Internat Protocol Address). Used when DHCP server is unavailable/busy, used to stop unusual broadcasting. Only available in LAN.

## Bonus: NAT (Network Address Translation)
**The IPv4 only has a bit above 4 billion addresses available, but there are obviously way more machines...**
- NAT (Network Address Translation) is used mainly in routers to allow machines in an internet to use the same global IP address, while assigning each machine a private IP address which uses addresses that are reserved for private use.
- This allows many machines to share the same private IP as long as they are in different networks, while allowing connection to the internet using only one public IP address
- Pros: Efficient allocation of limited resources, improved security and privacy as private IP is not shown to public, all hidden behind the same public IP
- Cons: Potential issues with translation may cause routing errors

# Resourcs
- Amino E. (2010). *Sanpunkan Network Kisokouza* [3 Minute Network Basic Lecture], Tokyo: Gizyutsu-hyouronsya, inc.
- Peers from 42 Tokyo *Special Thanks!*

# Submission Details
This project requires 10 files exported by the training interface (level1.json ... level0.json) to be stored in the root repository along with this README.md file.  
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
AI was used to help the student understand the debug messages from the NetPractice interface. Once student learned what the major error messages meant, AI was no longer used for the project