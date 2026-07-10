# tcpdump-packet-analysis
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


## Key Findings & Verification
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
