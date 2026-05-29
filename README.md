# Designing Cisco Enterprise Networks (ENSLD) (300-420) Free Sample Questions

Prepare for the **Designing Cisco Enterprise Networks (ENSLD)** exam with these **free practice questions** covering key topics tested on the real exam.
*Need more? [Get the full question bank](https://mockingowl.com/exams/cisco/300-420/).*

## Sample Questions

### Question 1

An engineer is designing a BGP solution supporting a VXLAN environment over a Layer 3 IPv4 network fabric with these requirements:
• provide Layer 2 adjacency
• allow VM migration of workloads between sites
• IGP is OSPF

Which BGP address family must the engineer choose?

- A) L2VPN VPLS-VPWS
- B) L2VPN EVPN
- C) IPv4 unicast
- D) VPNv4

<details>
<summary>Click to reveal answer</summary>

**Answer: B) L2VPN EVPN**
</details>

---

### Question 2

An engineer is designing an IPv4 addressing plan for an enterprise with 1000 branches. Each branch requires a prefix for data and a prefix for voice. Each prefix must accommodate up to 128 hosts, and prefixes must facilitate summarization at aggregation points in the network. The security team requires a simple method for identifying voce prefixes. Which allocation does the engineer recommend from the RFC1918 address space?

- A) /24 prefixes for data from 10.0.0.0/15 and /24 prefixes for voice from 172.16.0.0/15
- B) /24 prefixes for data from 10.0.0.0/8 and /24 prefixes for voice from the next contiguous /24 prefix per site
- C) /25 prefixes for data from 10.0.0.0/8 end /25 prefixes for voice from the next contiguous /25 prefix per branch
- D) /24 prefixes for data from 10.0.0.0/8 and /24 prefixes for voice from 172.16.0.0/12

<details>
<summary>Click to reveal answer</summary>

**Answer: B) /24 prefixes for data from 10.0.0.0/8 and /24 prefixes for voice from the next contiguous /24 prefix per site**
</details>

---

### Question 3

A company wants to deploy IPv6 within its existing network infrastructure. All current infrastructure equipment supports IPv6, and the company wants a migration strategy that must not require purchasing additional equipment. The plan must keep operational management costs low, support IPv6 multicast, and allow applications to migrate using DNS. Which strategy must the company choose?

- A) hybrid ISATAP tunnel model
- B) hybrid manual tunnel model
- C) dual-stack model
- D) service block model

<details>
<summary>Click to reveal answer</summary>

**Answer: C) dual-stack model**
</details>

---

### Question 4

An engineer is designing a multicast network for a company specializing in VoD content. Receivers are across the Internet, and for performance reasons, the multicast framework must be close to the receivers within each AS. For high availability, if the sources in one AS are no longer available, the receivers of that AS must be able to receive the VoD content from the sources in another AS. Which feature must the design include?

- A) SSM
- B) anycast RP
- C) bidirectional PIM
- D) MSDP

<details>
<summary>Click to reveal answer</summary>

**Answer: D) MSDP**
</details>

---

### Question 5

An engineer must connect a new remote site to an existing OSPF network. The new site consists of two low-end routers, one for WAN, and one for LAN. There is no demand for traffic to pass through this area. Which area type does the engineer choose to provide minimal router resource utilization, while still allowing for full connectivity to the rest of the network?

- A) not so stubby
- B) totally not so stubby
- C) totally stubby area
- D) stubby area

<details>
<summary>Click to reveal answer</summary>

**Answer: C) totally stubby area**
</details>

---

### Question 6

Which information update is earned by OMP and enables the Cisco SD-WAN to build a secure overlay fabric on top of any public or private transport without regard for the actual link IP?

- A) TLOC
- B) RLOC
- C) DTLS
- D) LISP PITR

<details>
<summary>Click to reveal answer</summary>

**Answer: A) TLOC**
</details>

---

### Question 7

What are two advantages of the Cisco SD-WAN technology? (Choose two.)

- A) easier deployment
- B) improved application experience
- C) optimized cloud connectivity
- D) consistent connectivity
- E) proactive network management

<details>
<summary>Click to reveal answer</summary>

**Answer: B) improved application experience and C) optimized cloud connectivity**
</details>

---

### Question 8

A network engineer is redesigning a company's QoS solution. The company is currently using IP Precedence, but the engineer plans to move to DiffServ. It is important that the new solution provide backward compatibility with the current solution. Which technology should the design include?

- A) expedited forwarding
- B) assured forwarding
- C) class selector code points
- D) default per-hop behavior

<details>
<summary>Click to reveal answer</summary>

**Answer: C) class selector code points**
</details>

---

### Question 9

Company A recently acquired another company. Users of the newly acquired company must be able to access a server that exists on Company A's network, both companies use overlapping IP address ranges. Which action conserves IP address space and provides access to the server?

- A) Use a single IP address to create overload NAT
- B) Use a single IP address to create a static NAT entry
- C) Build one-to-one NAT translation for every user that needs access
- D) Re-IP overlapping address space in the acquired company

<details>
<summary>Click to reveal answer</summary>

**Answer: A) Use a single IP address to create overload NAT**
</details>

---

### Question 10

An engineer must design a management network that enables SSH, NTP, FTP, and SNMP over the production network. The design requires the management of routers and switches that exist across different networks. Which feature must the design include?

- A) Management Plane Protection
- B) dedicated management console connection per device
- C) terminal server
- D) dedicated management VRF connection per device

<details>
<summary>Click to reveal answer</summary>

**Answer: D) dedicated management VRF connection per device**
</details>

---

### Question 11

A customer plans to adopt distributed QoS in their enterprise WAN. The policy must allow for individual packet marking according to the type of treatment required and for forwarding based on hop-by-hop treatment locally defined on each device. Which technology must the customer select?

- A) CBWFQ
- B) LLQ
- C) Diffserv
- D) IntServ

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Diffserv**
</details>

---

### Question 12

What is the role of a control-plane node in a Cisco SD-Access architecture?

- A) fabric device that connects wired endpoints to the SD-Access fabric
- B) map system that manages endpoint to device relationships
- C) fabric device that connects APs and wireless endpoints to the SD-Access fabric
- D) map system that manages External Layer 3 networks

<details>
<summary>Click to reveal answer</summary>

**Answer: B) map system that manages endpoint to device relationships**
</details>

---

### Question 13

An engineer is designing a PIM Anycast RP solution between two data centers. The design must ensure that RP1 in DC1 and RP2 in DC2 inform each other about specific sources that have joined locally. Which solution must the engineer choose?

- A) Provision the RPs on the same IP subnet and extend the subnet at Layer 2 between data centers
- B) Enable MSDP between RPs using separate unique loopback interfaces
- C) Enable MSDP between RPs using the configured Anycast RP address
- D) No action is required because PIM registers from the source will, by default, reach each RP

<details>
<summary>Click to reveal answer</summary>

**Answer: B) Enable MSDP between RPs using separate unique loopback interfaces**
</details>

---

### Question 14

The customer solution requires QoS to support streaming multimedia over a WAN. An architect chooses to use Per-Hop Behavior. Which solution should the engineer use to classify and mark traffic traveling between branch sites?

- A) CBWFQ with DSCP AF2
- B) LLQ with DSCP EF
- C) CBWFQ with DSCP AF3
- D) LLQ with DSCP AF4

<details>
<summary>Click to reveal answer</summary>

**Answer: C) CBWFQ with DSCP AF3**
</details>

---

### Question 15

What statement is true regarding the current time in Enterprise Networking history?

- A) advent of IoT
- B) technology pace of change
- C) pervasive use of mobile devices
- D) advent of cloud computing

<details>
<summary>Click to reveal answer</summary>

**Answer: A) advent of IoT**
</details>

---

### Question 16

Which two overlay network design considerations must be made for a Cisco SD-Access network? (Choose two.)

- A) LAN automation for deployment
- B) Layer 3 to the access design
- C) Reduce subnets and simplify DHCP management
- D) Dedicated IGP process for the fabric
- E) Avoid overlapping IP subnets

<details>
<summary>Click to reveal answer</summary>

**Answer: C) Reduce subnets and simplify DHCP management and E) Avoid overlapping IP subnets**
</details>

---

### Question 17

In Cisco SD-Access, virtual networks create segmentation that allows for separation of users and resources. How is this type of segmentation described?

- A) stretched
- B) micro
- C) macro
- D) inter-VN

<details>
<summary>Click to reveal answer</summary>

**Answer: C) macro**
</details>

---

### Question 18

What is the purpose of a Cisco SD-Access underlay network?

- A) to abstract IP-based connectivity from physical connectivity
- B) to emulate LAN segments to transport Layer 2 frames over a Layer 3 network
- C) to establish physical connectivity between switches and routers
- D) to provide virtualization by encapsulating network traffic over IP tunnels

<details>
<summary>Click to reveal answer</summary>

**Answer: C) to establish physical connectivity between switches and routers**
</details>

---

### Question 19

An engineer is designing a BGP network for a large customer. To permit efficient scaling, the BGP domain is split into clusters. Which peering solution should be used between the route reflectors in different clusters for the BGP routes to be propagated appropriately?

- A) The route reflectors should be made dents of each other
- B) The route reflectors should be nonclients with regards to each other
- C) The route reflectors should not have any kind of BGP peering
- D) The route reflectors should have peering through another nonclient router

<details>
<summary>Click to reveal answer</summary>

**Answer: B) The route reflectors should be nonclients with regards to each other**
</details>

---

### Question 20

Which consideration must be made when designing a Cisco SD-Access fabric underlay?

- A) Subnets must be reduced to decrease latency
- B) Up to six control planes are supported
- C) The default MTU should be increased
- D) unified policy must be used

<details>
<summary>Click to reveal answer</summary>

**Answer: C) The default MTU should be increased**
</details>

---

## Practice Simulation

Test yourself under real exam conditions with a timed practice test:

▶️ [**Launch 300-420 Practice Simulator**](https://mockingowl.com/exams/cisco/300-420/practice-test/)

## Full Question Bank

Ready to pass? Get the complete exam with hundreds of questions, detailed explanations, and performance tracking:

📦 [**Purchase Full 300-420 Exam**](https://mockingowl.com/exams/cisco/300-420/)

---

*300-420 ENSLD practice test, ENSLD exam cost, CCNP Enterprise Design, 300-420 study guide, ENSLD blueprint, Cisco enterprise network design*
