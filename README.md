# Network Scanner

A lightweight Python command-line utility for discovering active hosts on a local network using ARP requests.

The tool scans a specified IP range, identifies hosts that respond to ARP requests, and displays their IP and MAC addresses.

## Features

* Scan a specified IP range from the command line.
* Generate ARP requests using Scapy.
* Broadcast ARP requests at Layer 2.
* Identify hosts responding to ARP requests.
* Retrieve the IP and MAC address of discovered hosts.
* Display scan results in a simple tabular format.
* Command-line interface built with Python's `argparse`.

## Requirements

* Linux
* Python 3
* Scapy
* Root privileges
* Network interface with access to the target local network

## Usage

```bash
python3 network_scanner.py -r <ip_range>
```

Example:

```bash
python3 network_scanner.py -r 192.168.44.0/24
```

### Arguments

| Argument        | Description      |
| --------------- | ---------------- |
| `-r`, `--range` | IP range to scan |

## Example

```text
root@kali:~# python3 network_scanner.py -r 192.168.44.0/24

IP			MAC Address
-------------------------------------------------------
192.168.44.1		00:50:56:c0:00:08
192.168.44.2		00:50:56:e2:19:b4
192.168.44.144		00:0c:29:13:9e:40
```

## How It Works

The utility follows a simple workflow:

1. Parse the target IP range using `argparse`.
2. Create an ARP request with Scapy targeting the specified IP range.
3. Create an Ethernet frame with the broadcast destination `ff:ff:ff:ff:ff:ff`.
4. Combine the Ethernet frame and ARP request.
5. Send the packet and wait for responses using Scapy's `srp()`.
6. Extract the source IP and MAC address from each response.
7. Display the discovered hosts.

The ARP request is created using:

```python
scapy.ARP(pdst=ip)
```

The Ethernet broadcast frame is created using:

```python
scapy.Ether(dst="ff:ff:ff:ff:ff:ff")
```

The two layers are combined using Scapy's packet composition operator:

```python
arp_broadcast / arp_request
```

## Technical Details

### ARP Discovery

The scanner uses ARP to discover hosts within the specified local network. Because ARP operates at Layer 2, the scanner is intended for local network segments rather than arbitrary remote networks.

### Packet Transmission

Scapy's `srp()` function is used to send and receive packets at Layer 2:

```python
scapy.srp(arp_request_broadcast, timeout=1, verbose=False)
```

Only the answered packets are processed by the scanner.

### Result Processing

For each responding host, the scanner extracts:

* Source IP address (`psrc`)
* Source MAC address (`hwsrc`)

The results are stored as dictionaries and subsequently displayed in a formatted table.

## Security Considerations

ARP-based network discovery generates traffic on the local network and may be visible to network monitoring and security controls.

Use this tool only on networks and systems where you have explicit authorization to perform network discovery.

## Usage Notice

This project is provided for authorized security testing, network administration, and educational use.

Only scan networks and systems where you have explicit authorization.

---

## 👤 Maintained By
This project is developed and maintained by **FM ByteShift Software**

**Fernando Magalhães** CEO – FM ByteShift Software  
✉️ [contact@fmbyteshiftsoftware.com](mailto:contact@fmbyteshiftsoftware.com)  
🌐 [fmbyteshiftsoftware.com](https://fmbyteshiftsoftware.com) 
