# Virtual Private Cloud (VPC)
A Virtual Private Cloud (VPC) is a secure, isolated section of a cloud provider’s infrastructure. This guide explores the benefits of VPCs, including enhanced security, control over resources, and customization options.

## VPC Components
- Subnets
- Route Tables
- Internet Gate Way
- NAT Gate Way
- Elastic IP
- Security Groups
- Network Access Control List
- VPC Peering

## Networking in AWS VPC

#### CIDR Block (IP Address Range)


CIDR **(Classless Inter-Domain Routing)** is a method for allocating IP addresses and routing that replaces the old class-based system **(Class A, B, C)**.
It uses a slash notation (like ```192.168.1.0/24```) to define the network prefix and improve IP address efficiency and routing flexibility.

Before going to ```CIDR block.```

Need to know some networking basics.

IP address is a **Internet Protocol address**. It is a logical address for electrical devices. An IP address consists of 32 bits, divided into 4 octets (8 bits each).

IP address calculating formula
```
-2^32 -n
```

Two IPs are there
- Private IP
- Public IP

```Private IP``` – An IP address used within a private network (like home, office, or VPC) and not accessible directly from the internet. It is used for internal communication between devices.

```Public IP``` – An IP address assigned by an ISP that is accessible over the internet. It allows devices or servers to communicate with external networks.

IPs are started ranges from ```0.0.0.0``` to ```255.255.255.255``` including private and public ips.

**IP RANGES**
```1.0.0.0``` to ```126.255.255.255```   - Class A Public
```128.0.0.0``` to ```191.255.255.255``` - Class B Public
```192.0.0.0``` to ```223.255.255.255``` - Class C Public
```224.0.0.0``` to ```239.255.255.255``` - Class D Public
```240.0.0.0``` to ```255.255.255.255``` - Class E Public

We can able to use Class A, B and C only, remaining D and E reserved for multicasting and research purposes.

 In class A, B and C have private ips
 
 ```10.0.0.0``` to ```10.255.255.255```
 ```172.16.0.0``` to ```172.31.255.255```
 ```192.168.0.0``` to ```192.168.255.255```
 
 these IPs are dedicated to private IPs
 
 ```127.0.0.0``` to ```127.255.255.255``` are Loopback IPs.
 
 ```169.254.0.0``` to ```169.254.255.255``` are APIPA (Automatic Private IP Address).
 
 There is purpose for seperating private and public IPs.
 
 Now a days we have million of electric devices and millions of domains. Each electrical devices and domain must should have one IP.
 
**Private IP** – Used for devices inside a private network (like laptops, servers, printers, or electrical/IoT devices). It is not directly accessible from the internet.

**Public IP** – Used for internet-facing resources like websites, application servers, or domains. It allows external users to access the service over the internet.
 
 | Class | IP Range Start | IP Range End       | Type   |
|-------|---------------|-------------------|--------|
| A     | 1.0.0.0       | 126.255.255.255   | Public |
| B     | 128.0.0.0     | 191.255.255.255   | Public |
| C     | 192.0.0.0     | 223.255.255.255   | Public |
| D     | 224.0.0.0     | 239.255.255.255   | Public |
| E     | 240.0.0.0     | 255.255.255.255   | Public |


| Class | Public IP Range              | Private IP Range        | Default Subnet Mask | CIDR  |
|-------|-----------------------------|-------------------------|---------------------|-------|
| A     | 1.0.0.0 – 126.255.255.255   | 10.0.0.0 – 10.255.255.255 | 255.0.0.0         | /8    |
| B     | 128.0.0.0 – 191.255.255.255 | 172.16.0.0 – 172.31.255.255 | 255.255.0.0   | /16   |
| C     | 192.0.0.0 – 223.255.255.255 | 192.168.0.0 – 192.168.255.255 | 255.255.255.0 | /24   |
| D     | 224.0.0.0 – 239.255.255.255 | N/A (Multicast)         | N/A                 | N/A   |
| E     | 240.0.0.0 – 255.255.255.255 | N/A (Experimental)      | N/A                 | N/A   |

 
For Example
```
10.0.0.0/16  --> for this we can get 65536 IPs
10.0.0.0/24   --> for this we can get 256  IPs
10.0.0.0/32   --> for this we can get 1 IP
```
Based on requirement we can configure or create IPs.
| 10 | 0    | 0      | 0 | /16  |
|-------|---------------|------------|-----------|-------|
| N | N    | H     | H | /16  |

**N --- Network Bit**
**H --- Host Bit**

 ##### **Subnet Mask**
 
A **subnet mask** is determined by the **prefix length**, which defines how many bits are used for the network portion and how many bits are used for the host portion of an IP address.
 
 | CIDR            | Network Bits | Host Bits | Subnet Mask       | Total IPs |
|-----------------|-------------|-----------|-------------------|-----------|
| 10.0.0.0/16     | 16          | 16        | 255.255.0.0       | 65,536    |
| 10.0.0.0/24     | 24          | 8         | 255.255.255.0     | 256       |
| 10.0.0.0/32     | 32          | 0         | 255.255.255.255   | 1         |

FOR EXAMPLE:

Take ```172.16.0.0/16``` and ranges of IPs

| Item            | Correct Value        |
|-----------------|---------------------|
| Network IP      | 172.16.0.0          |
| First Usable IP | 172.16.0.1          |
| Last Usable IP  | 172.16.255.254      |
| Broadcast IP    | 172.16.255.255      |
| Subnet Mask     | 255.255.0.0         |
| CIDR            | /16                 |
| Total IPs       | 65,536              |
| Usable IPs      | 65,534              |

This is in normal networking calculations. In ```AWS``` slightly different. AWS reserves 5 IPs per subnet.

| Item            | Correct Value        |
|-----------------|---------------------|
| Network IP      | 172.16.1.0          |
| VPC Router | 172.16.1.1          |
| DNS Server | 172.16.1.2          |
| Future use | 172.16.1.3          |
| First Usable IP | 172.16.1.4          |
| Last Usable IP  | 172.16.1.254      |
| Broadcast IP    | 172.16.1.255      |
| Subnet Mask     | 255.255.255.0         |
| CIDR            | /24                 |
| Total IPs       | 256             |
| Usable IPs      | 251              |

## VPC Creation

#### Your VPCs

Go to Your VPCs in AWS console create one VPC. Every region have one default VPC. Create one VPC in private IP range.
- Name VPC
- Select IPV4 address
- CIDR give ```10.0.0.0/16```
- Give tags and create one VPC.

#### Internet Gateway (IGW)

**Internet Gateway (IGW)** is a VPC component that allows communication between resources in a VPC and the internet.
It enables instances with public IP addresses to send and receive internet traffic.

After creating a VPC need to give internet connection. 
- Create IGW
- Name the Gateway
- Mention Tags and Create

After creating the Internet Gateway (IGW), it must be attached to the created VPC.

- Select IGW
- Go to actions
- Attach to your VPC

#### Subnets

**Subnets** are subdivisions of a VPC that divide the network into smaller, manageable segments.
They help organize resources and control traffic flow by associating them with route tables and security rules.

Create two subnets for public and private. Public subnets for web server and Private subnets for app and db servers. Subnets are very important to create instances.

- Create Subnet
- Select your VPC
- Name subnet
- Select Availablity Zone
- Subnet CIDR block
- For **Public** ```10.0.1.0/24```
- For **Private** ```10.0.2.0/24```
- Mention Tags and create subnets.

#### Route Tables

**Route Tables** contain a set of rules (routes) that determine where network traffic from a subnet is directed.
They control whether traffic goes to the internet (via IGW), NAT Gateway, VPC peering, or stays within the VPC.

Like subnets create two route tables public and private.
- Create route tables
- Name the route table [Public and Private]
- Select VPC
- Mention tags and create route table.

After creating the route table, attach the Internet Gateway (IGW) and associate the appropriate subnets — the public route table with the public subnet and the private route table with the private subnet.

- Select Route table
- Go to Subnet Association --> Edit Subnet Association
- Add appropriate subnets
- Save

Do for both private and public route tables.

Attach Internet Gateway IGW to Public Route table.

- Select Route table
- Go to Routes --> Edit Routes
- Destination ```0.0.0.0/0``` --> Target ```Internet Gateway```
- Save

#### Security Groups

**Security Groups** are virtual firewalls that control inbound and outbound traffic for instances in a VPC.
They allow you to define rules based on protocol, port number, and source or destination IP address.


Like Route tables need to create two Security Groups for Private and Public

Public Security Group
- Create Security Group
- Give name and description
- Select VPC
- Inbound Rules
    Allow **SSH** -- ```22```
    Allow **HTTP** -- ```80```
    Allow **HTTPS** -- ```443```
- Destination ```0.0.0.0/0```

Add rules as per the requirements.

Private Security Group
- Create Security Group
- Give name and description
- Select VPC
- Inbound Rules
  Allow **All TCP** --> ```0-65535```
- Destination ```Public Security Group ID```

For secure access mention the Public Security Group ID.

#### Instance for WEB Server and APP or DB server
Here is the corrected and more professional version:

We can create instances for **Web**, **Application**, and **Database** servers in public and private subnets.

- Instances in the **public subnet** have direct internet access (if associated with a public IP and Internet Gateway).
- Instances in the **private subnet** do not have direct internet access and are typically accessed securely through a **Bastion Host** or NAT Gateway.

This architecture improves security by exposing only the web layer to the internet while keeping application and database servers private.


#### Create Instance

**Instance** is a virtual server launched in the cloud to run applications and services.
In AWS, an EC2 instance provides compute capacity with configurable CPU, memory, storage, and networking.

In this setup, we need to create two instances, placing one in the public subnet and the other in the private subnet.

Instance in Public Subnet
- Launch Instance
- Name instance
- Select OS, Instance type and Key pair
- Network Settings --> edit
- Select VPC and Public Subnet
- Enable Auto-assign public IP
- Choose Public security group, which is created for this VPC.
- Configure Storage and Launch Instance.

Instance in Private Subnet
- Launch Instance
- Name instance
- Select OS, Instance type and Key pair
- Network Settings --> edit
- Select VPC and Private Subnet
- Disable Auto-assign public IP
- Choose Private security group, which is created for this VPC.
- Configure Storage and Launch Instance.

The public subnet instance can access the internet, whereas the private subnet instance cannot.
To reach the private instance, we connect via the public instance.

##### Internet to Private Subnet
 Internet access for the private subnet will be provided through a NAT Gateway.

#### NAT Gateway

**NAT Gateway** enables instances in a private subnet to access the internet for updates or downloads.
It prevents inbound internet traffic from directly reaching those private instances.

Internet connectivity through the NAT Gateway is enabled with the help of an Elastic IP address.

- Create NAT gateway
- Select VPC
- Connectivity type -Public
- Method of Elastic IP (EIP) allocation - Automatic (or) Manual
- Give tags and Create NAT Gateway.

#### Elastic IP

An Elastic IP is a fixed public IP address provided by Amazon Web Services (AWS) that remains associated with your account until you release it, allowing you to remap it to different instances as needed.

##### Mapping NAT Gateway to Private Route table

Associate the NAT Gateway with the private route table to enable internet access for the private instance.

Private Route Table

-Select Route table  --> Edit Routes.
- Destination ```0.0.0.0/0``` 
- Mention NAT Gateway
- Save

The private instance now has internet access.

A VPC allows you to separate resources into public and private subnets, improving security by exposing only necessary services to the internet.

It provides better network control, enabling private subnets to access the internet securely through components like a NAT Gateway while keeping internal resources protected.

## VPC Peering

VPC peering is a networking connection between two VPCs that allows them to communicate privately as if they were in the same network.

Create another VPC in the same region, a different region, or even in a different account.

**VPC Peering**

- Peering connections
- Name the peering
- Select the VPC ```Requester```
- Select the VPC ```Accepter```
- Give tags and Create peering connection

*Accepter VPC*

If the accepter VPC is in a different region, you need to specify the region. If it is in another AWS account, you must provide the account ID.

After the VPC peering connection is created, a peering request is sent to the accepter VPC. The accepter must approve the request for the connection to become active.

Once completed, you need to add the corresponding CIDR block to the route tables of each VPC.

For Example:

VPC-1 - ```10.0.0.0/16```
VPC-2 - ```172.16.0.0/12```

Mention VPC-2 CIDR block in VPC-1 route table.

Mention VPC-1 CIDR block in VPC-2 route table.

**VPC-1**

- Select Route table  --> Edit Routes.
- Destination ```172.16.0.0/12``` 
- Mention VPC Peering ID
- Save

**VPC-2**

- Select Route table  --> Edit Routes.
- Destination ```10.0.0.0/16``` 
- Mention VPC Peering ID
- Save

**Security Groups**
- Allow inbound/outbound rules in Security Groups

Once Done. VPC Peering done succesfully.

Now, the instance in VPC-1 can securely communicate with the instance in VPC-2 using private IP addresses.

**Private Communication** – VPC Peering allows two VPCs to communicate with each other using private IP addresses, as if they are part of the same network.

**No Transitive Peering** – VPC Peering does not support transitive routing. If VPC-A is peered with VPC-B, and VPC-B is peered with VPC-C, VPC-A cannot communicate with VPC-C through VPC-B.









