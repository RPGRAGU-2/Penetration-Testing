### Nmap

    A practical reference for network reconnaissance, host discovery, port scanning, service enumeration, and scan reporting.

**Tool** : nmap (network mapper)
**Platform** : Linux / Kali Linux
**Purpose** : Network discovery and security auditing

## Basic Syntax

    nmap [scan_type] [options] [target]

# Nmap Cheat Sheet — Junior Penetration Tester

> A practical reference for network reconnaissance, host discovery, port scanning, service enumeration, and scan reporting.

**Tool:** Nmap (Network Mapper)  
**Platform:** Linux / Kali Linux  
**Purpose:** Network discovery and security auditing

---

## 1. Basic Syntax

```bash
nmap [scan_type] [options] [target]
```

Examples:

```bash
nmap 192.168.56.101
nmap localhost
nmap 192.168.56.0/24
nmap example.local
```

---

## 2. Target Specification

| Flag                     | Description                      |
| ------------------------ | -------------------------------- |
| `-iL file.txt`           | Read targets from a file         |
| `-iR 10`                 | Generate 10 random targets       |
| `--exclude IP`           | Exclude a target                 |
| `--excludefile file.txt` | Exclude targets listed in a file |
| `-n`                     | Disable DNS resolution           |
| `-R`                     | Force reverse DNS resolution     |
| `--resolve-all`          | Scan all resolved addresses      |
| `--system-dns`           | Use the system DNS resolver      |

Examples:

```bash
# Scan a single IP
nmap 192.168.56.101

# Scan an entire subnet
nmap 192.168.56.0/24

# Scan multiple targets
nmap 192.168.56.101 192.168.56.102

# Scan an IP range
nmap 192.168.56.1-50

# Scan targets from a file
nmap -iL targets.txt

# Exclude a particular IP
nmap 192.168.56.0/24 --exclude 192.168.56.10
```

---

## 3. Host Discovery

Host discovery determines which machines are reachable.

| Flag           | Description                        |
| -------------- | ---------------------------------- |
| `-sn`          | Host discovery only; no port scan  |
| `-Pn`          | Skip normal host discovery         |
| `-sL`          | List targets without scanning them |
| `-PS`          | TCP SYN discovery probe            |
| `-PA`          | TCP ACK discovery probe            |
| `-PU`          | UDP discovery probe                |
| `-PE`          | ICMP echo discovery probe          |
| `-PP`          | ICMP timestamp discovery probe     |
| `-PM`          | ICMP address mask discovery probe  |
| `-PO`          | IP protocol discovery              |
| `--traceroute` | Trace network path to targets      |

Examples:

```bash
# Discover active hosts
nmap -sn 192.168.56.0/24

# Skip host discovery
nmap -Pn 192.168.56.101

# List targets without scanning
nmap -sL 192.168.56.0/24

# TCP SYN discovery
nmap -sn -PS22,80,443 192.168.56.0/24

# ICMP discovery
nmap -sn -PE 192.168.56.0/24

# Display network route
nmap --traceroute 192.168.56.101
```

**Important:**

- `-sn` does not perform a port scan.
- `-Pn` assumes targets are online and proceeds with requested scans.
- A host that doesn't respond to discovery probes is not necessarily offline. Firewalls may block those probes.

---

## 4. Port Scanning Techniques

This is one of the most important Nmap sections.

| Flag  | Scan type   | Description                                        |
| ----- | ----------- | -------------------------------------------------- |
| `-sS` | TCP SYN     | SYN scan; commonly used with raw-packet privileges |
| `-sT` | TCP Connect | Uses the operating system's connect() call         |
| `-sU` | UDP         | Scans UDP ports                                    |
| `-sA` | TCP ACK     | Helps examine firewall filtering behavior          |
| `-sW` | TCP Window  | Examines TCP window responses                      |
| `-sN` | TCP Null    | Sends TCP probes without flags                     |
| `-sF` | TCP FIN     | Sends TCP FIN probes                               |
| `-sX` | TCP Xmas    | Sends FIN, PSH and URG probes                      |
| `-sO` | IP Protocol | Identifies supported IP protocols                  |

Examples:

```bash
# TCP SYN scan
sudo nmap -sS 192.168.56.101

# TCP Connect scan
nmap -sT 192.168.56.101

# UDP scan
sudo nmap -sU 192.168.56.101

# ACK scan
sudo nmap -sA 192.168.56.101

# Scan TCP and UDP
sudo nmap -sS -sU 192.168.56.101
```

**Understanding SYN scanning:**

A TCP SYN scan examines the initial TCP handshake without completing a normal application connection.

Typical interpretation:

- SYN/ACK: Port is likely open.
- RST: Port is closed.
- No response or certain ICMP errors: Port may be filtered.

---

## 5. Port Specification

| Flag                     | Description                     |
| ------------------------ | ------------------------------- |
| `-p 80`                  | Scan a specific port            |
| `-p 1-1000`              | Scan a port range               |
| `-p-`                    | Scan all TCP ports (1–65535)    |
| `-p 22,80,443`           | Scan selected ports             |
| `-F`                     | Fast scan; fewer common ports   |
| `--top-ports 100`        | Scan the 100 most common ports  |
| `--top-ports 1000`       | Scan the 1000 most common ports |
| `--exclude-ports 80,443` | Exclude specified ports         |
| `-r`                     | Scan ports sequentially         |

Examples:

```bash
# Scan SSH
nmap -p 22 192.168.56.101

# Scan HTTP and HTTPS
nmap -p 80,443 192.168.56.101

# Scan ports 1–1000
nmap -p 1-1000 192.168.56.101

# Scan every TCP port
nmap -p- 192.168.56.101

# Scan common 1000 ports
nmap --top-ports 1000 192.168.56.101

# Fast scan
nmap -F 192.168.56.101

# Scan TCP and UDP port selections
sudo nmap -sS -sU -p T:22,80,443,U:53,161 192.168.56.101
```

---

## 6. Service and Version Detection

Finding an open port is only the beginning. You also need to identify what service is running behind it.

| Flag                      | Description                        |
| ------------------------- | ---------------------------------- |
| `-sV`                     | Detect service versions            |
| `--version-intensity 0-9` | Adjust version detection intensity |
| `--version-light`         | Use lighter version detection      |
| `--version-all`           | Try all version probes             |
| `--version-trace`         | Display version detection activity |

Examples:

```bash
# Identify services and versions
nmap -sV 192.168.56.101

# Scan selected ports with version detection
nmap -sV -p 22,80,139,445 192.168.56.101

# Lightweight version detection
nmap -sV --version-light 192.168.56.101

# Detailed version detection
nmap -sV --version-all 192.168.56.101
```

Example output:

```text
PORT     STATE SERVICE     VERSION
22/tcp   open  ssh         OpenSSH 4.7p1
80/tcp   open  http        Apache httpd 2.2.8
139/tcp  open  netbios-ssn Samba smbd
445/tcp  open  netbios-ssn Samba smbd
```

**Pentesting note:** Service versions provide useful leads for further research, but an identified version alone does not prove that a vulnerability exists.

---

## 7. Operating System Detection

| Flag                | Description                                                            |
| ------------------- | ---------------------------------------------------------------------- |
| `-O`                | Enable OS detection                                                    |
| `-O --osscan-limit` | Limit OS detection to promising targets                                |
| `--osscan-guess`    | Make more aggressive OS guesses                                        |
| `-A`                | Enable OS detection, version detection, default scripts and traceroute |

Examples:

```bash
# Basic OS detection
sudo nmap -O 192.168.56.101

# OS detection with additional guessing
sudo nmap -O --osscan-guess 192.168.56.101

# Comprehensive scan
sudo nmap -A 192.168.56.101
```

Example output:

```text
OS details: Linux 2.6.X
Device type: general purpose
Running: Linux
Network Distance: 1 hop
```

**Note:** OS detection is based on network-stack fingerprinting. Results are estimates, not guaranteed identifications.

---

## 8. Nmap Scripting Engine (NSE)

NSE allows Nmap to run Lua-based scripts for tasks such as service enumeration, network discovery and security checks.

| Flag                 | Description                  |
| -------------------- | ---------------------------- |
| `-sC`                | Run default NSE scripts      |
| `--script name`      | Run a particular script      |
| `--script-help name` | Display script documentation |
| `--script-args`      | Supply script arguments      |
| `--script-updatedb`  | Update the script database   |
| `--script-trace`     | Show script communication    |

Examples:

```bash
# Run default scripts
nmap -sC 192.168.56.101

# Combine service detection and default scripts
nmap -sC -sV 192.168.56.101

# Run HTTP title script
nmap --script http-title -p 80 192.168.56.101

# Run SSH host-key enumeration
nmap --script ssh-hostkey -p 22 192.168.56.101

# Run SMB protocol enumeration
nmap --script smb-protocols -p 445 192.168.56.101

# Display script documentation
nmap --script-help smb-protocols
```

### Common NSE categories

| Category    | Purpose                                      |
| ----------- | -------------------------------------------- |
| `default`   | General-purpose scripts                      |
| `safe`      | Scripts designed to avoid disrupting targets |
| `discovery` | Discover additional network information      |
| `version`   | Service/version detection support            |
| `auth`      | Authentication-related checks                |
| `vuln`      | Vulnerability detection                      |
| `intrusive` | Potentially disruptive scripts               |
| `brute`     | Password guessing scripts                    |
| `exploit`   | Exploitation-related scripts                 |
| `malware`   | Malware-related detection                    |

Use the `safe` and `discovery` categories as useful starting points in a lab. Other categories require careful script-by-script review and explicit authorization.

---

## 9. Timing and Performance

Nmap provides timing templates to control scan speed.

| Flag             | Description                     |
| ---------------- | ------------------------------- |
| `-T0`            | Paranoid                        |
| `-T1`            | Sneaky                          |
| `-T2`            | Polite                          |
| `-T3`            | Normal (default)                |
| `-T4`            | Aggressive                      |
| `-T5`            | Insane                          |
| `--min-rate`     | Set minimum packet sending rate |
| `--max-rate`     | Set maximum packet sending rate |
| `--host-timeout` | Maximum time allowed per host   |
| `--scan-delay`   | Delay between probes            |
| `--max-retries`  | Limit probe retransmissions     |

Examples:

```bash
# Normal timing
nmap -T3 192.168.56.101

# Faster scan in a controlled lab
nmap -T4 192.168.56.101

# Limit scan duration per host
nmap --host-timeout 5m 192.168.56.101

# Limit probe retransmissions
nmap --max-retries 2 192.168.56.101
```

**Note:** Faster scans can miss results, overload fragile services, or trigger monitoring alerts. Choose timing based on the assessment scope and network conditions.

---

## 10. Output and Reporting

Never forget to save scan results. They are useful for documentation, comparison and reporting.

| Flag                | Description                         |
| ------------------- | ----------------------------------- |
| `-oN file`          | Normal output                       |
| `-oX file`          | XML output                          |
| `-oG file`          | Grepable output                     |
| `-oA name`          | Save all three output formats       |
| `-v`                | Increase verbosity                  |
| `-vv`               | Increase verbosity further          |
| `-d`                | Debugging output                    |
| `--reason`          | Show why Nmap assigned a state      |
| `--open`            | Display open or possibly open ports |
| `--packet-trace`    | Display packet activity             |
| `--stats-every 10s` | Periodic scan statistics            |
| `--append-output`   | Append rather than overwrite output |

Examples:

```bash
# Save normal output
nmap -oN scan.txt 192.168.56.101

# Save XML output
nmap -oX scan.xml 192.168.56.101

# Save all formats
nmap -oA initial_scan 192.168.56.101

# Increase verbosity
nmap -vv 192.168.56.101

# Show reasons for port states
nmap --reason 192.168.56.101

# Display only open or possibly open ports
nmap --open 192.168.56.101
```

Recommended reporting command:

```bash
sudo nmap -sS -sV -sC -O -oA reconnaissance 192.168.56.101
```

---

## 11. Understanding Port States

Nmap does not simply report ports as open or closed. It uses several states.

| State        | Meaning                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `open`       | An application is listening on the port                                                       |
| `closed`     | The port is reachable, but no application is listening                                        |
| `filtered`   | Nmap cannot determine whether the port is open because filtering prevents a reliable response |
| `unfiltered` | The port is reachable, but its open/closed status cannot be determined                        |
| `open        | filtered`                                                                                     | Nmap cannot distinguish between open and filtered   |
| `closed      | filtered`                                                                                     | Nmap cannot distinguish between closed and filtered |

Important:

- Open does not automatically mean vulnerable.
- Filtered does not mean closed.
- Open|filtered is an ambiguous result, not confirmation that a service is running.

---

## 12. Practical Reconnaissance Workflows

### Workflow A — Initial discovery

```bash
nmap -sn 192.168.56.0/24
```

Purpose: Identify active hosts in the authorized lab subnet.

### Workflow B — Initial port scan

```bash
nmap -sS -T3 192.168.56.101
```

Purpose: Identify commonly used open TCP ports.

### Workflow C — Full TCP port scan

```bash
sudo nmap -sS -p- -T3 192.168.56.101
```

Purpose: Check the complete TCP port range.

### Workflow D — Service enumeration

```bash
nmap -sV -sC -p 22,80,139,445 192.168.56.101
```

Purpose: Identify services, versions and useful service information.

### Workflow E — OS identification

```bash
sudo nmap -O 192.168.56.101
```

Purpose: Estimate the target operating system.

### Workflow F — Comprehensive assessment

```bash
sudo nmap -A -T3 -oA comprehensive_scan 192.168.56.101
```

Purpose: Combine OS detection, version detection, default NSE scripts and traceroute.

### Workflow G — UDP reconnaissance

```bash
sudo nmap -sU --top-ports 100 192.168.56.101
```

Purpose: Investigate common UDP services.

---

## 13. Useful Troubleshooting Commands

```bash
# Check Nmap version
nmap --version

# Display available network interfaces and routes
nmap --iflist

# Display help
nmap -h

# Display detailed manual
man nmap

# Display available NSE scripts
ls /usr/share/nmap/scripts/

# Update the NSE script database
sudo nmap --script-updatedb
```

---

## 14. Important Best Practices

1. Always establish the authorized scope before scanning.
2. Start with host discovery and gradually increase scan depth.
3. Use service detection to identify what is actually running.
4. Do not assume an open service is vulnerable.
5. Verify software versions and investigate configuration weaknesses.
6. Save scan results using `-oA`.
7. Record the target, date, scan options and findings.
8. Avoid unnecessarily aggressive scans on production systems.
9. Read NSE script documentation before running unfamiliar scripts.
10. Correlate Nmap findings with other evidence before reporting vulnerabilities.

---

## 15. Quick Reference — Most Frequently Used Flags

| Flag       | Function                         |
| ---------- | -------------------------------- |
| `-sn`      | Host discovery                   |
| `-Pn`      | Skip host discovery              |
| `-sS`      | TCP SYN scan                     |
| `-sT`      | TCP Connect scan                 |
| `-sU`      | UDP scan                         |
| `-sV`      | Service/version detection        |
| `-sC`      | Default NSE scripts              |
| `-O`       | OS detection                     |
| `-A`       | Comprehensive detection          |
| `-p-`      | All TCP ports                    |
| `-F`       | Fast scan                        |
| `-T4`      | Faster timing template           |
| `-n`       | Disable DNS resolution           |
| `-oN`      | Normal output                    |
| `-oX`      | XML output                       |
| `-oA`      | All major output formats         |
| `-v`       | Verbose output                   |
| `--reason` | Explain scan results             |
| `--open`   | Show open or possibly open ports |

---

**End of Nmap Cheat Sheet**

Reference: https://nmap.org/book/man.html

Always use Nmap within an authorized assessment scope.

#### common commands:

- Pn - sends a ping probe
- sV - scans service version
- O - scans OS
- A - Aggressive scan that includes OS and service scans
- sT - Standard TCP scan
- T4 - balance between speed and accuracy
- --script - uses a built-in script to scan
- v - verbosity (more information or details) / you can also stack verbosity

#### Usage:

```bash
    nmap -Pn <target ip>
```

```bash
    nmap -sV <target ip>
```

```bash
    nmap -A <target ip>
```

```bash
    nmap -T4 <target ip>
```

an example of mixed flags

```bash
    nmap -Pn -O -A --script="vuln" -T4 -vv <target ip>
```
