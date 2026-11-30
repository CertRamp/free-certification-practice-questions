# CompTIA Network+: free practice questions

12 original practice questions with answers and explanations. They are written against the official exam outline and are not taken from the real exam.

- Interactive version: https://certramplearning.com/practice-questions/comptia-network-plus-n10-009/
- Exam guide (format, domains, study plan): https://certramplearning.com/guides/comptia-network-plus-n10-009/

---

## Question 1

At which OSI layer do switches forward frames based on MAC addresses?

- **A.** Layer 1
- **B.** Layer 3
- **C.** Layer 2
- **D.** Layer 7

<details>
<summary>Show answer</summary>

**Answer: C.** Layer 3 switches can also route between VLANs.

- A: Layer 1 is the physical layer.
- B: Layer 3 is where routers forward packets by IP address.
- C: Correct. Switches operate at the data link layer.
- D: Layer 7 is the application layer.

</details>

## Question 2

How many usable host addresses does a /26 IPv4 subnet provide?

- **A.** 126
- **B.** 64
- **C.** 30
- **D.** 62

<details>
<summary>Show answer</summary>

**Answer: D.** Usable hosts = 2^(32 − prefix) − 2.

- A: That is a /25.
- B: This includes the network and broadcast addresses.
- C: That is a /27.
- D: Correct. A /26 has 64 addresses, minus network and broadcast addresses.

</details>

## Question 3

Which protocol provides reliable, connection-oriented delivery?

- **A.** UDP
- **B.** ICMP
- **C.** TCP
- **D.** ARP

<details>
<summary>Show answer</summary>

**Answer: C.** UDP is used where speed matters more than reliability, such as voice and video.

- A: UDP is connectionless.
- B: ICMP is used for diagnostics.
- C: Correct. TCP uses handshakes, acknowledgments and retransmission.
- D: ARP resolves IP addresses to MAC addresses.

</details>

## Question 4

A company wants to separate guest traffic from employee traffic on the same switches. What should be configured?

- **A.** A larger subnet mask for everyone
- **B.** Separate VLANs for guests and employees
- **C.** A second DNS server
- **D.** Port mirroring

<details>
<summary>Show answer</summary>

**Answer: B.** Routing and ACLs between VLANs control what traffic may pass.

- A: This does not separate traffic.
- B: Correct. VLANs create separate broadcast domains on shared hardware.
- C: DNS does not separate traffic.
- D: Mirroring copies traffic for analysis.

</details>

## Question 5

Two switches must carry traffic for multiple VLANs over a single link. What should the link be configured as?

- **A.** An access port
- **B.** A console port
- **C.** A loopback interface
- **D.** A trunk port using 802.1Q tagging

<details>
<summary>Show answer</summary>

**Answer: D.** Make sure the native VLAN and allowed VLANs match on both ends.

- A: Access ports carry one VLAN.
- B: Console ports are for management.
- C: Loopbacks are virtual interfaces.
- D: Correct. Trunks carry multiple VLANs with tags.

</details>

## Question 6

Which protocol is commonly used to collect performance data and alerts from network devices?

- **A.** SNMP
- **B.** FTP
- **C.** POP3
- **D.** RDP

<details>
<summary>Show answer</summary>

**Answer: A.** Use SNMPv3 for authentication and encryption.

- A: Correct. SNMP monitors and manages network devices.
- B: FTP transfers files.
- C: POP3 retrieves email.
- D: RDP provides remote desktop access.

</details>

## Question 7

Why should network diagrams and configuration baselines be kept up to date?

- **A.** They are only needed for audits once a year
- **B.** They help troubleshoot, plan changes and detect unauthorized changes
- **C.** They replace backups
- **D.** They make the network faster

<details>
<summary>Show answer</summary>

**Answer: B.** Baselines also help identify abnormal performance.

- A: They are needed for daily operations too.
- B: Correct. Accurate documentation speeds up operations and change control.
- C: Documentation is not a backup.
- D: Documentation does not change performance.

</details>

## Question 8

Which control limits which devices can connect to a switch port based on their MAC addresses?

- **A.** Port security
- **B.** NAT
- **C.** QoS
- **D.** DHCP relay

<details>
<summary>Show answer</summary>

**Answer: A.** 802.1X provides stronger, authentication-based network access control.

- A: Correct. Port security restricts allowed MAC addresses on a port.
- B: NAT translates addresses.
- C: QoS prioritizes traffic.
- D: DHCP relay forwards DHCP requests.

</details>

## Question 9

Which wireless security protocol should be used on a new access point?

- **A.** WEP
- **B.** WPA (TKIP)
- **C.** WPA3
- **D.** Open network

<details>
<summary>Show answer</summary>

**Answer: C.** Use WPA2-AES only where devices do not support WPA3.

- A: WEP is broken.
- B: WPA with TKIP is outdated.
- C: Correct. WPA3 is the current, strongest option.
- D: An open network has no encryption.

</details>

## Question 10

A user can reach websites by IP address but not by name. What is the most likely problem?

- **A.** A broken network cable
- **B.** A DHCP failure
- **C.** A failed switch
- **D.** DNS resolution

<details>
<summary>Show answer</summary>

**Answer: D.** Check the configured DNS servers and test with nslookup.

- A: Reaching IP addresses shows the connection works.
- B: The user has working IP connectivity.
- C: Connectivity works, so the switch is fine.
- D: Correct. Name resolution is failing while IP connectivity works.

</details>

## Question 11

Which command shows the path packets take to a destination and where delays occur?

- **A.** traceroute (tracert on Windows)
- **B.** ipconfig
- **C.** netstat
- **D.** arp -a

<details>
<summary>Show answer</summary>

**Answer: A.** Ping tests reachability; traceroute shows the route.

- A: Correct. It lists each hop on the path.
- B: ipconfig shows local configuration.
- C: netstat shows connections and ports.
- D: arp shows the ARP cache.

</details>

## Question 12

After a new cable run, a link only connects at 100 Mbps instead of 1 Gbps. What should be checked first?

- **A.** The DNS server
- **B.** The cable and terminations, such as category rating and wiring
- **C.** The email client
- **D.** The VLAN name

<details>
<summary>Show answer</summary>

**Answer: B.** A cable tester can confirm wiring faults and length issues.

- A: DNS does not affect link speed.
- B: Correct. Faulty or low-category cabling often forces lower speeds.
- C: Email software is unrelated.
- D: VLAN names do not affect link speed.

</details>

