# Lab 8: Doomsday

| | |
|---|---|
| **Name** | NUR AUNI NAJIHA BINTI MOHD ZAMRI |
| **Student ID** | 52215125840 |
| **Class** | L01-B04 |
| **Course** | IKB21403 Vulnerability Analysis |
| **Lab** | Lab 8 – Doomsday (Individual) |
| **Submission due** | 26 December 2026 |

> **Scope and authorisation.** All scanning and testing was performed only against the two Doomsday VulnHub virtual machines (`192.168.56.105` and `192.168.56.107`) running in an isolated VirtualBox host-only lab network (`192.168.56.0/24`), from my own Kali VM (`192.168.56.102`). The machine is from VulnHub (https://www.vulnhub.com/entry/doomsday-1,413/). I did not scan any other system.

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Scope & Objective](#2-scope--objective)
3. [Environment Setup](#3-environment-setup)
4. [Methodology Overview](#4-methodology-overview)
5. [Reconnaissance](#5-reconnaissance)
6. [Web Enumeration (Port 80)](#6-web-enumeration-port-80)
7. [Vulnerability Analysis & Findings](#7-vulnerability-analysis--findings)
8. [Attempted Foothold (Credential Reuse)](#8-attempted-foothold-credential-reuse)
9. [Limitation – Automated Login Testing](#9-limitation--automated-login-testing)
10. [Findings Summary & Remediation](#10-findings-summary--remediation)
11. [Lessons Learned](#11-lessons-learned)
12. [Status](#12-status)
13. [References](#13-references)

---

## 1. Executive Summary

Doomsday: 1 is a two-virtual-machine boot2root challenge themed around "The Stheno Corporation," in which the attacker must disable a fictional doomsday device and retrieve a flag from `http://192.168.56.105/flag.php`. The environment consists of an external, web-facing host (`192.168.56.105`) and an internal "control" host (`192.168.56.107`, hostname `stheno`) that is only reachable from the external host, requiring a pivot.

This assessment performed full reconnaissance, service enumeration, and vulnerability analysis of the external host. Key results: the web login portal was tested and found **not** vulnerable to SQL injection; phpMyAdmin 4.6.6 was identified but is protected by MySQL `auth_socket` authentication; and the custom POP3 service on port 110 was identified as a **password oracle** that leaks a fixed 16-word credential list. The custom service on port 30109 was analysed and determined to require an exact "version" string that was not recoverable from the external attack surface during this assessment. The assessment reached the credential-discovery stage; a confirmed interactive foothold was not obtained within the testing window.

---

## 2. Scope & Objective

- **Targets:** `192.168.56.105` (external / web-facing), `192.168.56.107` (internal control server — reachable only via .105)
- **Objective:** Disable the doomsday devices and retrieve the flag from `http://192.168.56.105/flag.php`
- **Rules of engagement:** Isolated VirtualBox host-only lab network (`192.168.56.0/24`); authorised educational exercise.

---

## 3. Environment Setup

| Item | Value |
|------|-------|
| Virtualisation | Oracle VirtualBox |
| Host-only network | `vboxnet0` → "VirtualBox Host-Only Ethernet Adapter" |
| Network | IPv4 `192.168.56.1/24`, DHCP `192.168.56.101–254` |
| Attacker | Kali Linux 2026.3 (`192.168.56.102`, eth1) |
| Targets | Doomsday Server (`192.168.56.105`), Control Server (`192.168.56.107`) |

**Appliance integrity (from VulnHub):**
```
MD5:  F3F924A8E6E07F754CD2F34CFDFEB503
SHA1: F7A9C3F42829DA6947E390B3C51D4D772B50D92E
```

**Setup notes:**
- Both OVAs ship with a host-only adapter named `vboxnet0` (Linux name). On Windows this must be mapped to "VirtualBox Host-Only Ethernet Adapter" or the VM refuses to start (`physical network interfaces were not found: vboxnet0`).
- Both Doomsday VMs must run simultaneously; the countdown timer is cosmetic.

---

## 4. Methodology Overview

| Phase | Activity | Tools |
|-------|----------|-------|
| 1 | Host discovery | netdiscover |
| 2 | Port / service scanning | nmap |
| 3 | Web enumeration | gobuster, feroxbuster, nikto, browser source review |
| 4 | Web vulnerability testing | sqlmap |
| 5 | Service analysis | searchsploit, curl, netcat |
| 6 | Credential attacks | hydra, custom scripts, Python poplib |
| 7 | Resource / stego analysis | exiftool, binwalk, strings, steghide |

---

## 5. Reconnaissance

### 5.1 Host Discovery
```
sudo netdiscover -i eth1 -r 192.168.56.0/24
```
| IP | Role |
|----|------|
| 192.168.56.1 | Host / gateway |
| 192.168.56.100 | DHCP server |
| **192.168.56.105** | **Doomsday Server (primary target)** |
| **192.168.56.107** | **Control Server (internal)** |

![Host discovery](images/01-netdiscover.png)

### 5.2 Port Scan — 192.168.56.105
```
sudo nmap -p- --min-rate 2000 -oN nmap-allports.txt 192.168.56.105
sudo nmap -sC -sV -p 22,80,110,30109 -oN nmap-services.txt 192.168.56.105
```
| Port | Service | Version / Notes |
|------|---------|-----------------|
| 22/tcp | SSH | OpenSSH 7.9p1 Debian 10+deb10u1 |
| 80/tcp | HTTP | Apache httpd 2.4.38 (Debian); title "The Stheno Corporation" |
| 110/tcp | POP3 | Custom server (`+OK POP3 server ready`) — not fingerprinted by nmap |
| 30109/tcp | unknown | Custom raw TCP service; replies `Verison Out Of Date` to all input |

![All ports](images/02-nmap-allports.png)
![Service versions](images/03-nmap-services.png)

---

## 6. Web Enumeration (Port 80)

The index page is a countdown ("TIME UNTIL DOOMSDAY DEVICE IS ACTIVATED") themed around The Stheno Corporation.

![Web countdown page](images/04-web-countdown.png)

### 6.1 Content Discovery
```
gobuster dir -u http://192.168.56.105 -w /usr/share/wordlists/dirb/common.txt -x php,txt,html
feroxbuster -u http://192.168.56.105 -w /usr/share/wordlists/dirb/big.txt -x php,txt,bak,zip
```
Paths found: `flag.php`, `index.php`, `/login/`, `/phpmyadmin/`, `/resources/` (directory listing enabled), `/javascript/` (403 Forbidden), `server-status` (403).

![Gobuster results](images/06-gobuster.png)

### 6.2 Nikto
```
nikto -h http://192.168.56.105
```
Notable results: Apache 2.4.38 outdated; `/login/` sets a `PHPSESSID` cookie without the `httponly` flag; uncommon header `x-ob-mode: 1` on phpMyAdmin pages; phpMyAdmin present.

![Nikto results](images/07-nikto.png)

### 6.3 Source Analysis
- The countdown is driven by client-side `/resources/countdown.js`. The timer value is server-set in a hidden field (`<input id="time" ... value="41982">`) and is cosmetic.
- `/login/` is a custom PHP login portal (Medusa logo, "Stheno Corporation Login Portal"). Form: `POST /login/index.php` with fields `username`, `password`, `LoginUser`. The string **"Username/Password Does not exist" is hardcoded in the page HTML** and displays on every request (relevant for automated testing — see §9).

![Login portal](images/05-login-portal.png)

---

## 7. Vulnerability Analysis & Findings

### 7.1 SQL Injection — Login Portal (Negative)
```
sqlmap -u "http://192.168.56.105/login/index.php" \
  --data="username=admin&password=admin" --batch --level=3 --risk=2 --dbs
```
**Result:** The `username` and `password` parameters are **not injectable**. SQL injection is **not** a valid vector here.

### 7.2 phpMyAdmin 4.6.6 — Protected by Socket Authentication
Version identified via `/phpmyadmin/doc/html/index.html` → **phpMyAdmin 4.6.6**.

![phpMyAdmin version](images/08-phpmyadmin-version.png)

```
searchsploit phpmyadmin 4.6
# → phpMyAdmin 4.6.2 - (Authenticated) Remote Code Execution (40185.py)
```
The only exploit for this branch is **authenticated** RCE. Login attempts with default credentials failed with:
```
mysqli_real_connect(): (HY000/1698): Access denied for user 'root'@'localhost'
```
**Error 1698 indicates the MySQL `root` account uses the `auth_socket` plugin** — it can only authenticate via the local Unix socket, never with a password through phpMyAdmin. Without a valid non-root DB credential, phpMyAdmin is **not** exploitable remotely.

![phpMyAdmin socket-auth error](images/09-phpmyadmin-socket-error.png)

### 7.3 Custom Service — Port 30109 (Version Gate)
```
echo "1.0" | nc 192.168.56.105 30109      # → Verison Out Of Date
curl -sv http://192.168.56.105:30109/     # → "Received HTTP/0.9 when not allowed" (not HTTP)
```
The service is a **raw TCP listener** that reads one line, compares it against an expected "version," and replies `Verison Out Of Date` for any non-match. Testing showed it is not a numeric comparison (`0.0`–`9.9` and large values all rejected), not HTTP, and does not accept the 16 leaked words. The expected version string was **not recoverable from the external attack surface** and is believed to be obtainable only after an internal foothold. This service is assessed to be the final "disable the device" step rather than the entry point.

### 7.4 Custom POP3 (Port 110) — Password Oracle *(Key Finding)*
Using a mythology-themed username list (the box references the Gorgons — Stheno, Euryale, Medusa — and Perseus), hydra confirmed valid credentials:
```
hydra -L users.txt -P pass.txt -f 192.168.56.105 pop3
# → [110][pop3] login: stheno   password: perseus
```

![Hydra POP3 crack](images/10-hydra-pop3-crack.png)

Investigation with Python `poplib` revealed the service is a **fake oracle**: it accepts `USER`/`PASS` and returns `+OK` for valid passwords, but **every mailbox command (`STAT`, `LIST`, `RETR`) returns `-ERR Auth Failed`** — there is no real mailbox (confirmed for all 16 usernames).

![POP3 fake oracle (poplib)](images/11-pop3-fake-oracle.png)

A full credential map (`hydra -L names.txt -P names.txt pop3`) returned **608 valid pairs**. Analysis showed the **username is irrelevant** — the service validates the *password* against a fixed set of **16 words**, regardless of username:
```
medusa, stheno, euryale, ceto, chrysaor, gorgon, perseus, athena,
poseidon, phorcys, pegasus, zeus, pandora, hera, hades, hermes
```

![POP3 608 valid pairs](images/12-pop3-608-pairs.png)

**Conclusion:** the POP3 service exists purely to **leak a 16-word password wordlist**. This is the intended purpose of port 110 and is the primary finding of this assessment.

---

## 8. Attempted Foothold (Credential Reuse)

The 16-word list was tested against the remaining authentication surfaces:

| Target | Method | Result |
|--------|--------|--------|
| SSH | hydra, Greek names × 16 words | No valid pair |
| SSH | hydra, system usernames (root/admin/user/…) × 16 words | No valid pair |
| Web portal `/login/` | scripted 16×16 with response-size detection | All 256 responses identical (864 bytes) — no success |
| Port 30109 | each of the 16 words sent as "version" | All rejected |
| `earth.jpg` | steghide with 16 words + `okeY` + empty passphrase | No data extracted |

Resource files under `/resources/` were also inspected (`exiftool`, `binwalk`, `strings`, `steghide`); no hidden credentials were recovered.

![Resource file analysis](images/13-resources-strings.png)

A confirmed interactive foothold was **not** achieved within the testing window.

---

## 9. Limitation – Automated Login Testing

The `/login/` portal cannot be brute-forced with a simple failure-string match, because **"Username/Password Does not exist" is hard-coded in the page HTML** and returned on every response (including the initial GET). Any `hydra http-post-form` test using that string as the failure condition will mark *all* attempts — including a genuine success — as failures. Correct testing requires a distinct success signal (an HTTP redirect, a `Set-Cookie` session value, or a different response body). A scripted test comparing response sizes confirmed all 256 combinations of the 16 words returned an identical 864-byte page.

---

## 10. Findings Summary & Remediation

| # | Finding | Severity | Host | Remediation |
|---|---------|----------|------|-------------|
| 1 | Custom POP3 leaks a fixed password wordlist (password oracle) | High | .105 | Remove/replace the fake service; never expose credential-validation oracles. |
| 2 | Outdated phpMyAdmin 4.6.6 exposed publicly | Medium | .105 | Update phpMyAdmin; restrict access by IP / behind auth. |
| 3 | Outdated Apache httpd 2.4.38 | Low | .105 | Upgrade to a current 2.4.x release. |
| 4 | `PHPSESSID` cookie set without `HttpOnly` | Low | .105 | Set `HttpOnly` (and `Secure`) on session cookies. |
| 5 | Directory listing enabled on `/resources/` | Low | .105 | Disable `Options Indexes` in Apache config. |
| 6 | Weak, theme-guessable credentials | Medium | .105 | Enforce strong password policy; disable predictable accounts. |

**Positive control noted:** MySQL `root` correctly uses `auth_socket`, preventing remote password login (good practice).

---

## 11. Lessons Learned

- **Enumerate every service, including unusual ones.** The non-standard POP3 and the port-30109 service were central to the box, not distractions.
- **A negative result is a finding.** Confirming the login is *not* SQL-injectable and that phpMyAdmin is socket-locked narrowed the attack surface meaningfully.
- **Understand a service before attacking it.** Recognising the POP3 as a fake oracle (via `poplib` behaviour) revealed its real purpose: leaking a wordlist.
- **Theme-based credential guessing is effective on CTF targets.** The Gorgon/Greek-mythology theme directly produced valid credentials.
- **Automated tooling needs a correct oracle.** The hard-coded error string on the login page shows why blindly trusting a hydra failure-string can hide a real success.

---

## 12. Status

- **Reconnaissance & enumeration:** Complete.
- **Vulnerability analysis:** Complete (findings above).
- **Foothold:** Reached credential-discovery stage; interactive shell not obtained in the testing window.
- **Flag (`flag.php`):** Not captured (`flag.php` returns "CTF has not been completed yet").

*Outstanding work: determine the authentication target unlocked by the 16-word list, obtain the foothold, pivot to `192.168.56.107`, derive the port-30109 version, disable the device, and retrieve the flag.*

---

## 13. References

- VulnHub — Doomsday: 1 — https://www.vulnhub.com/entry/doomsday-1,413/
- Exploit-DB — phpMyAdmin 4.6.2 (Authenticated) RCE — 40185
- Tools: nmap, gobuster, feroxbuster, nikto, sqlmap, hydra, netcat, searchsploit, Python poplib, steghide, binwalk, exiftool
