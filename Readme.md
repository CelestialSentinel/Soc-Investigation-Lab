# SOC Attack Investigation Lab

## Overview

This project demonstrates the setup of a small-scale SOC
(Security Operations Center) monitoring environment using
Splunk Enterprise and the Splunk Universal Forwarder.

The lab was designed to simulate centralized log collection
and security monitoring across virtual machines.

---

## Lab Architecture

| Component | Role |
|---|---|
| Host Machine | Splunk Enterprise SIEM |
| Kali Linux VM | Attacker + Log Forwarder |
| Metasploitable2 | Vulnerable Target |

---

## Technologies Used

- Splunk Enterprise
- Splunk Universal Forwarder
- Kali Linux
- Metasploitable2
- VirtualBox

---

## Network Configuration

| Device | IP Address |
|---|---|
| Host Machine | 192.168.56.1 |
| Kali Linux | 192.168.56.101 |
| Metasploitable2 | 192.168.56.102 |

---

## Forwarder Configuration

The Splunk Universal Forwarder was installed on the Kali Linux VM
and configured to send logs to the Splunk Enterprise instance
running on the host machine.

### Forward Server

```bash
192.168.56.1:9997
```

### Monitored Logs

```bash
/var/log/auth.log
/home/kali/.bash_history
```

---

## Log Verification

Successful ingestion was verified using Splunk searches such as:

```spl
index=*
```

```spl
source="/var/log/auth.log"
```

```spl
source="/home/kali/.bash_history"
```

---

## Detection Opportunities

This environment can be extended to detect:

- SSH brute-force attacks
- Port scanning activity
- Reverse shell connections
- Suspicious authentication attempts
- Privilege escalation attempts

---

## Skills Demonstrated

- SIEM setup and configuration
- Log forwarding and ingestion
- Basic SOC workflow implementation
- Linux log analysis
- Network configuration
- Security monitoring fundamentals

---