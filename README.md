# Wireshark Network Analysis
A mini-project demonstrating network packet capture and analysis using tcpdump.
# Project 1: Network Detective (Basic Packet Capture & Analysis)

## Objective
The purpose of this project was to use `tcpdump` within an Ubuntu Linux environment to capture, filter, and analyze live network traffic. Specifically, I isolated Internet Control Message Protocol (ICMP) traffic to understand the structure of a standard network ping request and reply.

## Tools & Environment Used
* **OS:** Ubuntu Linux (Virtual Machine)
* **Tool:** `tcpdump` (CLI Packet Analyzer)
* **Protocols Analyzed:** ICMP (Ping)

## Step-by-Step Walkthrough

### 1. Identifying the Network Interface
First, I identified the active network interface on my Ubuntu system using the `ip link show` command. My active interface was `enp0s3`.

### 2. Capturing Traffic
I executed `tcpdump` with administrative privileges to capture ICMP traffic and write it directly to a packet capture (`.pcap`) file for analysis:
bash
sudo tcpdump -i enp0s3 icmp -w capture.pcap

While the capture was running, I opened a separate terminal and generated traffic by pinging Google's public DNS:
bash
ping -c 4 8.8.8.8


### 3. Packet Analysis
After stopping the capture using `Ctrl + C`, I analyzed the saved `capture.pcap` file using the following command to review the packet headers:
bash
tcpdump -r capture.pcap -n -v


## Analysis and Results
The packet analysis successfully showed the 4-way handshake of the ICMP echo requests and echo replies. 

* **Source IP:** 10.0.2.15
* **Destination IP:** 8.8.8.8 (Google DNS)

|Screenshot of Terminal 
<img width="2880" height="1372" alt="Screenshot From 2026-07-10 15-58-55 (Copy)" src="https://github.com/user-attachments/assets/2062d664-766a-43d4-9374-7eaca38b0715" />

  
|Screenshot of Packet Capture in Wireshark
<img width="2880" height="1452" alt="Screenshot 2026-07-10 174400" src="https://github.com/user-attachments/assets/75cfdbd8-27f3-44e5-8023-8d7b29b9372c" />

## Skills Demonstrated
* Utilizing Linux CLI networking tools.
* Filtering packet captures by specific protocols (`icmp`).
* Saving and reading `.pcap` files for incident analysis.







---

# Project 2: Hunting Cleartext Credentials (Packet Sniffing)

### 1. Objective
The goal of this project was to simulate a classic network vulnerability: a user authenticating over an unencrypted network connection. By capturing the raw network packets and analyzing them in Wireshark, I demonstrated how legacy, non-secure protocols (like HTTP, FTP, or Telnet) expose sensitive data—such as usernames and passwords—to anyone listening on the network interface.

### 2. Network Topology & Tools Used
*   **Operating System:** Ubuntu Linux (Running inside VirtualBox)
*   **Sniffing Tool:** `tcpdump` (Command-line packet analyzer)
*   **Analysis Tool:** Wireshark (GUI network protocol analyzer)
*   **Simulation Tool:** `netcat` (`nc`) used to establish an unencrypted TCP client/server connection.
*   **Target Interface:** `any` (Listening across all active local network interfaces)

### 3. Step-by-Step Implementation

#### Phase 1: Setting the Sniffer
I initialized `tcpdump` to monitor all inbound and outbound traffic specifically communicating on **Port 8080** (a common alternative port for web servers) and directed the raw output to a packet capture file.

bash
`sudo tcpdump -i any port 8080 -w ~/creds.pcap`


Phase 2: Simulating the Vulnerable Service & Login
To safely simulate network traffic locally without browsing external sites, I utilized three separate terminal sessions to act as a Server, a packet sniffer, and a Client:

The Server: I set up a mock listening service on Port 8080 using netcat:

Bash
`nc -l -p 8080`
The Client: In a separate terminal, I established a direct TCP handshake to the listening service using the local loopback address (127.0.0.1):

Bash
`nc 127.0.0.1 8080`
The Data Transmission: Once connected, I manually transmitted simulated authentication credentials across the virtual wire:

Plaintext
`USER: admin
PASS: SecretPassword123!`
tcpdump successfully registered the network activity and captured 20 packets during the session before the capture was terminated via Ctrl + C.

|Screenshot of the 3 different terminals (Sniffer, server, and client)
<img width="2880" height="1372" alt="Screenshot From 2026-07-11 13-40-13 (1)" src="https://github.com/user-attachments/assets/98ace734-35e8-49be-8468-ba770d49c304" />

## 4. Analysis & Results
After transferring the creds.pcap file to the host machine, I opened it within Wireshark.

Instead of painstakingly parsing individual TCP segments, I utilized Wireshark’s Follow TCP Stream feature `(Analyze -> Follow -> TCP Stream)`. This utility automatically strips away the lower-layer protocol headers and reconstructs the data payload exactly as it was read by the application layer.

Because the data was sent over a raw, unencrypted TCP stream, the credentials were immediately visible in plain text:
<img width="2876" height="1528" alt="Wireshark Unencrypted credentials capture" src="https://github.com/user-attachments/assets/9cdd8cc6-0c53-43b4-9a07-7dc34e4b7640" />

5. Key Takeaways & Remediation
The Danger of Plaintext: This exercise proves that any protocol sending data without transport-layer security (TLS/SSL) allows an attacker performing a Man-in-the-Middle (MitM) attack or packet sniffing to easily harvest corporate credentials.

Security Best Practices:

*Legacy unencrypted protocols must be entirely phased out or blocked at the firewall level (e.g., enforce HTTPS over HTTP, SFTP over FTP, and SSH over Telnet).
*Authentication payloads must always be encrypted in transit using robust cryptographic TLS protocols to ensure confidentiality.

### Phase 6: Skills Demonstrated
*   **Network Packet Sniffing:** Proficient in configuring and deploying `tcpdump` via the Linux CLI to target specific network interfaces and ports.
*   **Traffic Simulation & Inter-Process Communication:** Experience in utilizing `netcat` (`nc`) to establish local client-server connections and generate targeted TCP network traffic for analysis.
*   **Protocol Analysis & Reconstruction:** Skilled in navigating Wireshark, identifying core network protocols, and utilizing advanced streams utilities (`Follow TCP Stream`) to extract application-layer data payloads.
*   **Vulnerability Identification:** Capable of diagnosing unencrypted data streams and recognizing security posture flaws related to cleartext authentication protocols.
*   **Network Security Remediation:** Knowledgeable in implementing defensive strategies, including legacy protocol deprecation and mandatory Transport Layer Security (TLS/SSL) enforcement.
