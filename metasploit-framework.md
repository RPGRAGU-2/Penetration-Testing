# Metasploit Framework Cheat Sheet

### Junior Penetration Tester | Kali Linux

> A practical reference for Metasploit Framework covering module management, auxiliary enumeration, configuration, sessions, database management and reporting.

---

## 1. Introduction

Metasploit Framework (MSF) is an open-source penetration-testing framework developed by Rapid7.

### Main Components

| Component    | Description                                     |
| ------------ | ----------------------------------------------- |
| `msfconsole` | Main command-line interface                     |
| Exploit      | Module for testing known vulnerabilities        |
| Auxiliary    | Scanning, enumeration and information gathering |
| Payload      | Code executed through an exploit                |
| Encoder      | Payload encoding                                |
| NOP          | No-operation generators                         |
| Post         | Post-exploitation assessment                    |
| Meterpreter  | Advanced interactive payload environment        |
| `msfvenom`   | Payload generation utility                      |

---

## 2. Installation and Launching

```bash
# Update package information
sudo apt update

# Install Metasploit
sudo apt install metasploit-framework

# Launch Metasploit
msfconsole

# Launch without banner
msfconsole -q

# Check version
msfconsole --version
```

### Database Management

```bash
# Initialize database
sudo msfdb init

# Check database status
sudo msfdb status

# Start database
sudo msfdb start

# Stop database
sudo msfdb stop
```

Inside MSFconsole:

```text
db_status
```

---

## 3. Basic MSFconsole Commands

| Command    | Description                |
| ---------- | -------------------------- |
| `help`     | Display available commands |
| `?`        | Display help               |
| `banner`   | Display Metasploit banner  |
| `version`  | Display framework version  |
| `history`  | Display command history    |
| `clear`    | Clear terminal             |
| `exit`     | Exit MSFconsole            |
| `quit`     | Exit MSFconsole            |
| `back`     | Leave current module       |
| `info`     | Display module information |
| `search`   | Search modules             |
| `show`     | Display module information |
| `use`      | Select a module            |
| `previous` | Return to previous module  |

---

## 4. Module Types

| Module    | Directory    | Purpose                  |
| --------- | ------------ | ------------------------ |
| Auxiliary | `auxiliary/` | Scanning and enumeration |
| Exploit   | `exploits/`  | Vulnerability testing    |
| Payload   | `payloads/`  | Payload implementations  |
| Post      | `post/`      | Post-exploitation        |
| Encoder   | `encoders/`  | Payload encoding         |
| NOP       | `nops/`      | No-operation generators  |
| Evasion   | `evasion/`   | Evasion-related testing  |

### Understanding Module Paths

Example:

```text
auxiliary/scanner/smb/smb_version
```

Breakdown:

- `auxiliary`: Module category.
- `scanner`: Module function.
- `smb`: Service or protocol.
- `smb_version`: Specific module.

---

## 5. Searching for Modules

| Command                 | Description              |
| ----------------------- | ------------------------ |
| `search keyword`        | Search modules           |
| `search type:auxiliary` | Search auxiliary modules |
| `search type:exploit`   | Search exploit modules   |
| `search type:post`      | Search post modules      |
| `search platform:linux` | Filter Linux modules     |
| `search cve:2021`       | Search by CVE            |
| `search name:smb`       | Search by module name    |

### Examples

```text
# Search SMB modules
search smb

# Search auxiliary SMB modules
search type:auxiliary smb

# Search HTTP modules
search http

# Search by CVE
search cve:2021-44228

# Search Linux modules
search platform:linux
```

---

## 6. Module Inspection and Navigation

| Command         | Description                      |
| --------------- | -------------------------------- |
| `use MODULE`    | Select module                    |
| `info MODULE`   | Display module details           |
| `show options`  | Display module options           |
| `show advanced` | Display advanced options         |
| `show targets`  | Display supported targets        |
| `show actions`  | Display available actions        |
| `show missing`  | Display missing required options |
| `back`          | Leave current module             |

### Example

```text
search type:auxiliary smb

info auxiliary/scanner/smb/smb_version

use auxiliary/scanner/smb/smb_version

show options
```

---

## 7. Important Configuration Options

| Option    | Description                  |
| --------- | ---------------------------- |
| `RHOST`   | Remote target host           |
| `RHOSTS`  | Remote target host or hosts  |
| `RPORT`   | Remote port                  |
| `LHOST`   | Local host address           |
| `LPORT`   | Local listening port         |
| `PAYLOAD` | Selected payload             |
| `TARGET`  | Target configuration         |
| `THREADS` | Number of concurrent threads |
| `SESSION` | Existing session identifier  |

### Configuration Commands

| Command             | Description             |
| ------------------- | ----------------------- |
| `set OPTION VALUE`  | Set module option       |
| `setg OPTION VALUE` | Set global option       |
| `get OPTION`        | Display module option   |
| `getg OPTION`       | Display global option   |
| `unset OPTION`      | Remove module option    |
| `unsetg OPTION`     | Remove global option    |
| `save`              | Save datastore settings |

### Examples

```text
# Set a target
set RHOSTS 192.168.56.101

# Set a port
set RPORT 445

# Display configured target
get RHOSTS

# Set a global target
setg RHOSTS 192.168.56.101

# Remove module option
unset RPORT

# Remove global option
unsetg RHOSTS
```

**Note:** Global settings can carry across modules. Always verify your target and options before executing a module.

---

## 8. Auxiliary Modules

Auxiliary modules perform scanning, enumeration and other security assessments.

### Useful SMB Modules

| Module                                 | Purpose                           |
| -------------------------------------- | --------------------------------- |
| `auxiliary/scanner/smb/smb_version`    | SMB version identification        |
| `auxiliary/scanner/smb/smb_enumshares` | SMB share enumeration             |
| `auxiliary/scanner/smb/smb_enumusers`  | SMB user enumeration              |
| `auxiliary/scanner/smb/smb_ms17_010`   | MS17-010 vulnerability assessment |
| `auxiliary/scanner/smb/smb2`           | SMB2 support checks               |

### Other Useful Module Categories

| Category                      | Purpose             |
| ----------------------------- | ------------------- |
| `auxiliary/scanner/ssh/`      | SSH enumeration     |
| `auxiliary/scanner/http/`     | HTTP enumeration    |
| `auxiliary/scanner/ftp/`      | FTP enumeration     |
| `auxiliary/scanner/portscan/` | Port scanning       |
| `auxiliary/scanner/netbios/`  | NetBIOS enumeration |

### Inspect an SMB Module

```text
use auxiliary/scanner/smb/smb_version

info

show options
```

Inspect module requirements and potential impact before running it.

---

## 9. Vulnerability Assessment

Metasploit provides modules for assessing known vulnerabilities.

### Important Terminology

| Term            | Description                                          |
| --------------- | ---------------------------------------------------- |
| CVE             | Common Vulnerabilities and Exposures                 |
| Check           | Module capability to assess vulnerability conditions |
| Rank            | Exploit reliability classification                   |
| References      | External vulnerability references                    |
| Targets         | Supported target configurations                      |
| Disclosure Date | Public disclosure date                               |

### Inspecting a Vulnerability Module

```text
# Search by CVE
search cve:2017-0144

# Inspect module information
info MODULE_PATH

# Select module
use MODULE_PATH

# Inspect options
show options

# Inspect supported targets
show targets
```

**Important:** A module being available does not establish that a target is vulnerable. Verify findings with independent evidence.

---

## 10. Session Management

A session represents an established interactive connection managed by Metasploit.

| Command          | Description                         |
| ---------------- | ----------------------------------- |
| `sessions`       | List available sessions             |
| `sessions -l`    | List sessions                       |
| `sessions -i ID` | Interact with session               |
| `sessions -k ID` | Terminate a session                 |
| `sessions -K`    | Terminate all sessions              |
| `sessions -v`    | Display verbose session information |

### Examples

```text
# List sessions
sessions

# Display session list
sessions -l

# Terminate a specific lab session
sessions -k 1
```

Always verify the session ID before performing session-management operations.

---

## 11. Job Management

Jobs are background tasks managed by Metasploit.

| Command      | Description              |
| ------------ | ------------------------ |
| `jobs`       | List running jobs        |
| `jobs -l`    | List active jobs         |
| `jobs -k ID` | Terminate a specific job |
| `jobs -K`    | Terminate all jobs       |

### Examples

```text
# List jobs
jobs

# Display active jobs
jobs -l

# Stop a specific job
jobs -k 1
```

### Sessions vs Jobs

| Sessions                       | Jobs                 |
| ------------------------------ | -------------------- |
| Established connections        | Background tasks     |
| Can provide interactive access | Run framework tasks  |
| Managed using `sessions`       | Managed using `jobs` |

---

## 12. Database Management

Metasploit uses PostgreSQL to store assessment information.

### Important Database Commands

| Command     | Description                   |
| ----------- | ----------------------------- |
| `db_status` | Check database connection     |
| `db_nmap`   | Run Nmap and store results    |
| `db_import` | Import scan results           |
| `db_export` | Export database information   |
| `hosts`     | List discovered hosts         |
| `services`  | List discovered services      |
| `vulns`     | List recorded vulnerabilities |
| `creds`     | List stored credentials       |
| `notes`     | Display stored notes          |
| `loot`      | Display collected loot        |
| `workspace` | Manage workspaces             |

### Examples

```text
# Check database
db_status

# List hosts
hosts

# List services
services

# List vulnerabilities
vulns

# List credentials
creds

# List notes
notes

# List loot
loot
```

### Import Nmap Results

```text
db_import nmap-scan.xml
```

### Run Nmap Through Metasploit

```text
db_nmap -sV 192.168.56.101
```

Scan results are recorded in the connected database.

---

## 13. Workspace Management

Workspaces organize different penetration-testing assessments.

```text
# Display workspaces
workspace

# Create workspace
workspace -a Metasploitable2

# Switch workspace
workspace Metasploitable2

# Delete workspace
workspace -d Metasploitable2
```

**Recommendation:** Maintain separate workspaces for separate lab environments.

---

## 14. Logging and Output

| Command          | Description             |
| ---------------- | ----------------------- |
| `spool filename` | Start console logging   |
| `spool off`      | Stop console logging    |
| `history`        | Display command history |
| `save`           | Save datastore settings |

### Examples

```text
# Start logging
spool metasploit-session.log

# Perform authorized lab enumeration

# Stop logging
spool off
```

Keep assessment logs organized and avoid recording sensitive credentials unnecessarily.

---

## 15. Metasploit Utilities

| Utility      | Purpose                  |
| ------------ | ------------------------ |
| `msfconsole` | Main framework interface |
| `msfvenom`   | Payload generation       |
| `msfdb`      | Database management      |

Check installed versions:

```bash
msfconsole --version
msfvenom --version
```

---

## 16. Practical Workflow — Kali to Metasploitable 2

Example authorized lab target: `192.168.56.101`

### Step 1: Launch Metasploit

```bash
msfconsole
```

### Step 2: Check database

```text
db_status
```

### Step 3: Create workspace

```text
workspace -a Metasploitable2
```

### Step 4: Initial service discovery

```text
db_nmap -sV -p 21,22,80,139,445 192.168.56.101
```

### Step 5: Review discovered services

```text
hosts
services
```

### Step 6: Search SMB modules

```text
search type:auxiliary smb
```

### Step 7: Inspect SMB version scanner

```text
info auxiliary/scanner/smb/smb_version
```

### Step 8: Review assessment records

```text
hosts
services
vulns
notes
```

---

## 17. Quick Reference

| Command         | Function                      |
| --------------- | ----------------------------- |
| `msfconsole`    | Launch framework              |
| `help`          | Help menu                     |
| `search`        | Search modules                |
| `use`           | Select module                 |
| `info`          | Module information            |
| `show options`  | Display module options        |
| `show advanced` | Advanced options              |
| `show targets`  | Supported targets             |
| `set`           | Set module option             |
| `setg`          | Set global option             |
| `unset`         | Remove module option          |
| `back`          | Exit current module           |
| `sessions`      | List sessions                 |
| `jobs`          | List background jobs          |
| `db_status`     | Database status               |
| `db_nmap`       | Nmap integration              |
| `db_import`     | Import scan results           |
| `hosts`         | List discovered hosts         |
| `services`      | List discovered services      |
| `vulns`         | List recorded vulnerabilities |
| `creds`         | List stored credentials       |
| `workspace`     | Manage workspaces             |
| `spool`         | Record console output         |
| `version`       | Framework version             |
| `exit`          | Exit console                  |

---

## 18. Best Practices

1. Establish an authorized assessment scope.
2. Understand modules before using them.
3. Begin with reconnaissance and auxiliary enumeration.
4. Inspect module options before execution.
5. Verify RHOSTS and global datastore settings.
6. Use separate workspaces for different assessments.
7. Record relevant findings and scan results.
8. Correlate vulnerability findings with independent evidence.
9. Avoid disruptive modules on production systems.
10. Document evidence, impact and remediation recommendations.

---

## References

- [Metasploit Framework — GitHub](https://github.com/rapid7/metasploit-framework)
- [Rapid7 Metasploit Documentation](https://docs.metasploit.com/)
- [MSFconsole Documentation](https://docs.metasploit.com/docs/using-metasploit/basics/using-metasploit.html)
- [Metasploit Installation Guide](https://docs.rapid7.com/metasploit/installing-the-metasploit-framework/)

---

**End of Metasploit Framework Cheat Sheet**

_For authorized penetration testing, security research and isolated lab environments._
