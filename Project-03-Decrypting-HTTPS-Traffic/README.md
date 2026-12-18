
# Project 3: Decrypting HTTPS Traffic with Wireshark
## Overview
Most web traffic today uses HTTPS encryption to keep data private. While this is great for privacy, it means security analysts can't easily see what's happening on the network when investigating suspicious activity.

In this project, I set up a lab to capture and decrypt live HTTPS traffic using Wireshark. By telling my browser to save session encryption keys into a log file, I was able to load those keys into Wireshark and reveal the hidden web requests, headers, and text beneath the encryption.

### Tools Used
* Operating System: Ubuntu Linux (inside VirtualBox)
* Packet Analyzer: Wireshark
* Web Browser: Mozilla Firefox
* Key Logging Setting: SSLKEYLOGFILE environment variable

#### Protocols Looked At: TCP, TLS, and HTTP/2

## Step-by-Step Process
### Step 1: Setting Up Key Logging
Set an environment variable in Linux named SSLKEYLOGFILE to point to a file called `tls_keys.log`:

Bash

`export SSLKEYLOGFILE=~/tls_keys.log`

`echo "export SSLKEYLOGFILE=~/tls_keys.log" >> ~/.bashrc`

Launched Firefox from that same terminal session so it would output temporary session keys into that file whenever I visited a website.
Confirmed that keys were being created by opening `~/tls_keys.log` in the terminal.

Screenshot of Terminal setting up Key-Logging:
<img width="2816" height="1324" alt="Designer" src="https://github.com/user-attachments/assets/2c076cfd-c32c-413f-b2f9-4ed979c07242" />



### Step 2: Capturing Traffic in Wireshark

I opened Wireshark within the virtual machine (`sudo wireshark`) and started a live packet capture on my network card (enp0s3) in Wireshark.
Browsed to [https://www.google.com](https://www.google.com) to generate encrypted web traffic.
Checked the initial packets in Wireshark. Before adding the keys, all web data appeared as encrypted, unreadable text inside the TLS packets.

### Step 3: Decrypting the Traffic

Added the `tls_keys.log` file into Wireshark under `Edit -> Preferences -> Protocols -> TLS`.
Wireshark automatically matched the keys to the captured session and unlocked the encrypted layer.

### Step 4: Reading the Decrypted Data

Applied the http2 filter to view the unlocked web traffic.
Opened the HTTP/2 Stream view to inspect the web requests and responses:
Request Headers: Found the method (GET), the web path (/complete/search...), and the browser info (user-agent).
Response Headers: Found the status code (200 OK) and data type (content-type: text/javascript).
Payload Data: Viewed the cleartext JSON search suggestions returned by the server.

Verification Screenshot
Figure 1: Decrypted HTTP/2 stream in Wireshark showing readable GET requests, status codes, and search payload data.
<img width="2880" height="1372" alt="Screenshot From 2026-07-23 21-37-40" src="https://github.com/user-attachments/assets/0397f2c1-3091-4874-80c0-dc41cb6daca9" />


## What I Learned & Why It Matters for Security

* How Analysts See Encrypted Traffic: Shows how security teams inspect encrypted traffic during an incident to see if a computer is downloading bad files or talking to a dangerous website.

* HTTP/1.1 vs HTTP/2: Learned that modern web traffic (HTTP/2) uses binary formatting instead of plain sentences. Even after decrypting TLS, you have to look at HTTP/2 frames or streams to read the headers clearly.

* Protecting Session Keys: Showed why restricting access to local files and environment variables is important, because anyone with access to those keys can decrypt web sessions.

## Skills Learned
* Using environment variables in Linux to capture session keys.

* Importing key log files into Wireshark to decrypt live traffic.

* Filtering and reading HTTP/2 request headers, response codes, and data payloads.
