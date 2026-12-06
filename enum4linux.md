# enum4linux

### SMB / NetBIOS Enumeration

**Tool:** enum4linux  
**Platform:** Kali Linux / Debian-based distributions  
**Category:** Information Gathering / Network Enumeration  
**Protocol:** SMB / NetBIOS

---

## 1. Introduction

enum4linux is a Linux-based enumeration tool used to extract information from Windows and Samba systems.

It acts as a wrapper around several Samba utilities:

- `smbclient`
- `rpcclient`
- `nmblookup`
- `net`

### Information that can be collected

- User accounts
- Machine accounts
- Groups and group memberships
- SMB shares
- Password policies
- Operating system information
- NetBIOS information
- Workgroup and domain information
- Printer information

### Default SMB ports

| Port | Protocol | Description             |
| ---- | -------- | ----------------------- |
| 139  | TCP      | NetBIOS Session Service |
| 445  | TCP      | SMB over TCP            |

---

## 2. Installation

```bash
sudo apt update
sudo apt install enum4linux -y
```

Verify installation:

```bash
enum4linux -h
```

Check dependencies:

```bash
which smbclient
which rpcclient
which nmblookup
which net
```

---

## 3. Basic Syntax

```bash
enum4linux [options] TARGET
```

Example:

```bash
enum4linux 192.168.56.101
```

If no enumeration options are specified, the tool performs its default simple enumeration.

---

## 4. Enumeration Flags

| Flag | Description                                            |
| ---- | ------------------------------------------------------ |
| `-a` | Perform all simple enumeration                         |
| `-U` | Enumerate user accounts                                |
| `-M` | Enumerate machine accounts                             |
| `-S` | Enumerate SMB shares                                   |
| `-G` | Enumerate groups and members                           |
| `-P` | Retrieve password policy                               |
| `-o` | Retrieve OS information                                |
| `-n` | Perform NetBIOS lookup                                 |
| `-i` | Retrieve printer information                           |
| `-l` | Retrieve limited LDAP information (domain controllers) |

### Examples

```bash
# Full enumeration
enum4linux -a 192.168.56.101

# User enumeration
enum4linux -U 192.168.56.101

# Machine enumeration
enum4linux -M 192.168.56.101

# Share enumeration
enum4linux -S 192.168.56.101

# Group enumeration
enum4linux -G 192.168.56.101

# Password policy
enum4linux -P 192.168.56.101

# OS information
enum4linux -o 192.168.56.101

# NetBIOS information
enum4linux -n 192.168.56.101

# Printer information
enum4linux -i 192.168.56.101
```

---

## 5. RID Enumeration

RID stands for Relative Identifier.

A RID is the account-specific portion of a Windows Security Identifier (SID).

RID enumeration can help identify user and group accounts through exposed SID lookup functionality.

| Flag       | Description                                                 |
| ---------- | ----------------------------------------------------------- |
| `-r`       | Enumerate users through RID cycling                         |
| `-R range` | Specify a custom RID range                                  |
| `-K n`     | Continue searching until n consecutive RIDs fail to resolve |
| `-k user`  | Supply known usernames for SID lookup                       |

### Examples

```bash
# Default RID enumeration
enum4linux -r 192.168.56.101

# Custom RID range
enum4linux -R 500-600 192.168.56.101

# Continue searching until 10 consecutive misses
enum4linux -K 10 192.168.56.101

# Supply known usernames
enum4linux -k administrator,guest 192.168.56.101
```

Default RID ranges:

```text
500-550
1000-1050
```

Note: RID enumeration depends on the target's configuration and permissions. A failed lookup does not establish that an account does not exist.

---

## 6. Authentication Options

Enum4linux supports authenticated enumeration.

| Flag           | Description                 |
| -------------- | --------------------------- |
| `-u username`  | Specify username            |
| `-p password`  | Specify password            |
| `-w workgroup` | Specify workgroup or domain |

### Examples

```bash
# Authenticated share enumeration
enum4linux -u labuser -p 'LAB_PASSWORD' -S 192.168.56.101

# Authenticated user enumeration
enum4linux -u labuser -p 'LAB_PASSWORD' -U 192.168.56.101

# Specify workgroup
enum4linux -w WORKGROUP -a 192.168.56.101
```

Security note: Avoid placing real passwords directly in terminal commands. They may be exposed through shell history or process information.

---

## 7. Detailed and Verbose Modes

| Flag | Description                                            |
| ---- | ------------------------------------------------------ |
| `-d` | Detailed enumeration; applies to user and share checks |
| `-v` | Verbose mode; displays underlying commands             |
| `-h` | Display help information                               |

Examples:

```bash
# Detailed user enumeration
enum4linux -d -U 192.168.56.101

# Detailed share enumeration
enum4linux -d -S 192.168.56.101

# Verbose enumeration
enum4linux -v -a 192.168.56.101
```

---

## 8. Additional Options

| Flag      | Description                                                 |
| --------- | ----------------------------------------------------------- |
| `-s file` | Use a file of candidate share names for share-name guessing |
| `-A`      | Aggressive mode; performs additional share write checks     |

Use these options only in an authorized test environment. Share write checks can modify remote resources.

---

## 9. Useful Command Combinations

```bash
# Users and groups
enum4linux -U -G TARGET

# Users and shares
enum4linux -U -S TARGET

# OS and NetBIOS information
enum4linux -o -n TARGET

# Shares, groups and password policy
enum4linux -S -G -P TARGET

# Detailed user and share enumeration
enum4linux -d -U -S TARGET

# Full enumeration with verbose output
enum4linux -v -a TARGET
```

---

## 10. Understanding Enumeration Results

### A. Domain and Workgroup Information

Example:

```text
Domain Name: WORKGROUP
Domain SID: S-1-5-21-XXXXXXXXXX
```

Interpretation:

- Identifies the reported workgroup/domain.
- Provides the associated security identifier.
- Helps understand the target's network environment.

### B. User Enumeration

Example:

```text
user:[root] rid:[0x3e8]
user:[msfadmin] rid:[0x3ea]
user:[user] rid:[0x3eb]
```

Interpretation:

- Account names discovered.
- Associated relative identifiers.
- Information about exposed account enumeration.

### C. Share Enumeration

Example:

```text
Sharename       Type      Comment
---------       ----      -------
print$          Disk      Printer Drivers
tmp             Disk      Temporary Files
opt             Disk
IPC$            IPC       IPC Service
```

Share types:

| Type    | Meaning                     |
| ------- | --------------------------- |
| Disk    | File-sharing resource       |
| IPC     | Inter-process communication |
| Printer | Printer resource            |

A listed share is not necessarily accessible. Permissions must be evaluated separately.

### D. Password Policy

Possible information:

- Minimum password length
- Password history
- Password complexity
- Account lockout threshold
- Lockout duration

This information can help identify weaknesses in account security configuration.

---

## 11. Output Documentation

Classic enum4linux does not provide the same built-in JSON/YAML output options as enum4linux-ng.

Use standard Linux output redirection:

```bash
# Save output to a text file
enum4linux -a TARGET > enum-results.txt

# Save and display output simultaneously
enum4linux -a TARGET | tee enum-results.txt

# Append results to an existing file
enum4linux -a TARGET | tee -a enum-results.txt
```

---

## 12. Practical Enumeration Workflow

For an authorized Kali-to-Metasploitable 2 lab:

### Step 1: Identify SMB services

```bash
nmap -sV -p 139,445 TARGET
```

### Step 2: Perform initial enumeration

```bash
enum4linux -a TARGET
```

### Step 3: Investigate user accounts

```bash
enum4linux -U TARGET
```

### Step 4: Investigate groups

```bash
enum4linux -G TARGET
```

### Step 5: Investigate shares

```bash
enum4linux -S TARGET
```

### Step 6: Investigate password policy

```bash
enum4linux -P TARGET
```

### Step 7: Save your findings

```bash
enum4linux -a TARGET | tee enum4linux-results.txt
```

---

## 13. Common Errors and Troubleshooting

| Error / Situation       | Possible explanation                           |
| ----------------------- | ---------------------------------------------- |
| Connection refused      | SMB service unavailable or connection rejected |
| Access denied           | Enumeration requires additional permissions    |
| NT_STATUS_ACCESS_DENIED | Requested operation is not permitted           |
| NT_STATUS_LOGON_FAILURE | Authentication failed                          |
| No users returned       | User enumeration restricted or unsupported     |
| No shares returned      | Share listing restricted or unavailable        |
| RPC connection failed   | RPC service unavailable or blocked             |
| NetBIOS lookup failed   | NetBIOS unavailable or filtered                |

Always correlate errors with Nmap results and the target's actual service configuration.

---

## 14. enum4linux vs enum4linux-ng

| Feature           | enum4linux       | enum4linux-ng |
| ----------------- | ---------------- | ------------- |
| Implementation    | Perl             | Python        |
| Full enumeration  | `-a`             | `-A`          |
| User enumeration  | `-U`             | `-U`          |
| Group enumeration | `-G`             | `-G`          |
| Share enumeration | `-S`             | `-S`          |
| Password policy   | `-P`             | `-P`          |
| OS information    | `-o`             | `-O`          |
| NetBIOS lookup    | `-n`             | `-N`          |
| JSON output       | No native option | `-oJ`         |
| YAML output       | No native option | `-oY`         |

### enum4linux-ng examples

```bash
# Full enumeration
enum4linux-ng -A TARGET

# Users
enum4linux-ng -U TARGET

# Groups and members
enum4linux-ng -Gm TARGET

# Shares
enum4linux-ng -S TARGET

# Save JSON
enum4linux-ng -A -oJ results TARGET

# Save YAML
enum4linux-ng -A -oY results TARGET
```

Do not mix command-line options between the two versions.

---

## 15. Quick Reference

| Flag | Function                 |
| ---- | ------------------------ |
| `-a` | All simple enumeration   |
| `-U` | User enumeration         |
| `-M` | Machine enumeration      |
| `-S` | Share enumeration        |
| `-G` | Group enumeration        |
| `-P` | Password policy          |
| `-o` | OS information           |
| `-n` | NetBIOS lookup           |
| `-i` | Printer information      |
| `-r` | RID cycling              |
| `-R` | Custom RID range         |
| `-K` | RID search threshold     |
| `-k` | Known usernames          |
| `-u` | Username                 |
| `-p` | Password                 |
| `-w` | Workgroup                |
| `-d` | Detailed mode            |
| `-v` | Verbose mode             |
| `-l` | Limited LDAP information |
| `-s` | Share-name guessing file |
| `-A` | Aggressive share checks  |
| `-h` | Help                     |

---

## 16. Best Practices

1. Confirm that the target is within the authorized assessment scope.
2. Check SMB ports before beginning enumeration.
3. Start with unauthenticated enumeration where permitted.
4. Document discovered accounts, groups and shares.
5. Check permissions separately from share discovery.
6. Record password-policy information
