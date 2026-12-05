# Penetration-Testing

penetration testing tools usage. contains commands and quick manuals for tools from enumeration to exploition

## Contents:

```mermaid
graph TD

A[Contents] --> B[Enumeration]
A --> C[Exploitation]
B --> D1[nmap]
```

### Nmap

#### commands:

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
