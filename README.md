# NETWORKWALKS-B084

# Cybersecurity & Penetration Testing Internship

A practical cybersecurity internship repository documenting hands-on activities, lab configurations, reconnaissance techniques, network discovery, password security, and penetration-testing fundamentals completed during the NetworkWalks Cybersecurity Internship.

**Internship Organization:** NetworkWalks  
**Internship Track:** Cybersecurity & Penetration Testing  
**Internship Batch:** B084  
**Intern:** Kandharapu Dinesh

---

## Repository Overview

This repository contains the practical tasks and documentation completed during the internship.

The work focuses on developing foundational cybersecurity skills through hands-on exercises involving:

- Virtual penetration-testing lab setup
- Kali Linux configuration
- Network configuration and troubleshooting
- Footprinting and reconnaissance
- DNS enumeration
- Web technology identification
- Web Application Firewall detection
- Network scanning and host discovery
- Password hash extraction
- Dictionary-based password cracking
- PDF password-recovery exercises
- Web reconnaissance and response analysis
- Evidence collection and technical documentation
- Security observations and risk analysis

---

# Week 01 – Cybersecurity Lab Setup

**Project:** W1-PM1 – Cybersecurity Lab Setup  
**Status:** Completed

## Objective

To build and configure a virtual penetration-testing environment using Oracle VirtualBox and Kali Linux, including network connectivity, static IP addressing, DHCP configuration, and host-to-guest file sharing.

## Tools & Technologies

- Oracle VirtualBox
- Kali Linux
- NetworkManager
- NAT Networking
- DHCP
- Linux Terminal
- Windows 11

## Implementation Workflow

### 1. Virtual Machine Setup
- Installed and configured Kali Linux in VirtualBox.
- Prepared Kali Linux as the testing environment.
- Configured the VM network adapter.

### 2. NAT Network Configuration
- Created a VirtualBox NAT Network.
- Configured subnet: `10.0.0.0/24`.
- Configured gateway: `10.0.0.1`.
- Enabled the DHCP server.

### 3. Static IP Configuration
- Assigned Kali Linux static IP: `10.0.0.2/24`.
- Configured gateway: `10.0.0.1`.
- Configured DNS: `8.8.8.8` and `1.1.1.1`.

### 4. DHCP Conflict Resolution
- Identified an IP address conflict.
- Changed DHCP server IP to `10.0.0.254`.
- Configured DHCP allocation range: `10.0.0.3–10.0.0.253`.
- Successfully resolved the IP conflict.

### 5. Shared Folder Configuration
- Configured Windows Downloads as a shared folder.
- Mounted the shared folder at `/downloads`.
- Enabled read/write access.
- Verified file creation from Kali Linux.

### 6. Clipboard and Drag-and-Drop
- Enabled bidirectional shared clipboard.
- Enabled bidirectional drag-and-drop.

### 7. Connectivity Testing
- Verified Kali network interface configuration.
- Tested external connectivity using ping.
- Verified internet access.

## Final Network Configuration

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Operating System | Kali Linux |
| Network Mode | NAT Network |
| Subnet | 10.0.0.0/24 |
| Gateway | 10.0.0.1 |
| Kali IP | 10.0.0.2/24 |
| DHCP Server | 10.0.0.254 |
| DHCP Range | 10.0.0.3–10.0.0.253 |
| DNS | 8.8.8.8, 1.1.1.1 |

## Key Outcomes

- Configured a Kali Linux testing environment.
- Established NAT-based network connectivity.
- Implemented static IP addressing.
- Resolved DHCP-related IP conflicts.
- Established host-to-guest file sharing.
- Verified internet connectivity.

---

# Week 02 – Footprinting & Network Scanning

**Modules Completed:**
- W2-PM1 – Footprinting with Multiple Kali Tools (Elective)
- W2-PM5 – Network Scanning with Zenmap (Mandatory)
- W2-PM-FINAL – Penetration Testing Report (Mandatory)

**Status:** Completed

## Objective

To perform practical reconnaissance and network discovery using Kali Linux tools and Zenmap, collect publicly available information about a domain, identify web technologies, inspect DNS records, detect WAF signatures, and discover active hosts on a local network.

## Tools & Technologies

- Kali Linux
- WHOIS
- WhatWeb
- Nslookup
- cURL
- WAFW00F
- DNSRecon
- Zenmap
- Nmap
- Windows 11

## Module 1: Footprinting with Multiple Kali Tools (W2-PM1)

Performed reconnaissance against `networkwalks.com` using multiple information-gathering tools.

### 1. WHOIS

**Command:**
```bash
whois networkwalks.com
```

**Purpose:** Collected public domain registration information, registrar details, registration dates, and nameservers.

**Observation:** Identified GoDaddy as the registrar and HostGator nameservers.

### 2. WhatWeb

**Command:**
```bash
whatweb networkwalks.com
```

**Purpose:** Identified publicly detectable web technologies and server information.

**Observation:** Detected Apache, WordPress, Bootstrap, and jQuery. The HTTPS endpoint returned HTTP 200 OK.

### 3. Nslookup

**Command:**
```bash
nslookup networkwalks.com
```

**Purpose:** Resolved the domain name and retrieved its IPv4 address.

**Observation:** The domain resolved to `192.232.216.135` through the configured DNS resolver.

### 4. cURL

**Command:**
```bash
curl -I https://networkwalks.com
```

**Purpose:** Inspected HTTP response headers from the HTTPS endpoint.

**Observation:** Received an HTTP/2 200 response and identified server and response-header information.

### 5. WAFW00F

**Command:**
```bash
wafw00f networkwalks.com
```

**Purpose:** Identified whether a Web Application Firewall signature could be detected.

**Observation:** Detected ModSecurity (SpiderLabs) WAF.

### 6. DNSRecon

**Command:**
```bash
dnsrecon -d networkwalks.com
```

**Purpose:** Enumerated publicly discoverable DNS records.

**Observation:** Identified SOA, NS, MX, A, TXT, and SRV records. DNSSEC query returned no answer.

## Module 2: Network Scanning with Zenmap (W2-PM5)

Performed local network discovery using Zenmap, the graphical interface for Nmap.

### Activities Performed

1. Installed and opened Zenmap on Windows.
2. Identified the local network subnet.
3. Performed a ping scan to discover active hosts.
4. Recorded discovered IP addresses.
5. Examined available MAC address and vendor information.
6. Reviewed host details.
7. Generated and examined the network topology view.

### Network Scanning Command

**Target subnet:**
```text
192.168.1.0/24
```

**Nmap command:**
```bash
nmap -sn 192.168.1.0/24
```

**Observation:**
- Scanned 256 IP addresses.
- Identified 6 live hosts.
- Recorded available MAC addresses and vendor information.
- Examined host details using Zenmap.
- Reviewed the discovered hosts through the topology view.

**Note:** The `-sn` option performs host discovery without a port scan.

## Key Outcomes

- Performed domain footprinting and reconnaissance.
- Retrieved domain registration and DNS information.
- Identified web technologies and server information.
- Inspected HTTPS response headers.
- Detected a ModSecurity WAF signature.
- Enumerated DNS records.
- Discovered six active hosts on the local subnet.
- Examined host details and network topology.

---

# Week 03 – Password Cracking

**Modules Completed:**
- W3-PM1 – Password Cracking with John the Ripper
- W3-PM2 – Password Cracking with NetworkWalks Tools

**Status:** Completed

## Objective

To understand password security, extract password hashes from protected PDF files, perform password-recovery exercises using different tools, and verify recovered passwords in an authorized lab environment.

## Tools & Technologies

- Kali Linux
- John the Ripper
- pdf2john
- RockYou Wordlist
- NetworkWalks Hash Calculator
- NetworkWalks Password Cracker
- Windows 11
- Web Browser

## Module 1: Password Cracking with John the Ripper (W3-PM1)

Performed password recovery on a password-protected PDF using John the Ripper in Kali Linux.

### Activities Performed

1. Checked the John the Ripper installation and version.
2. Prepared the password-protected PDF file.
3. Extracted the PDF password hash using `pdf2john`.
4. Saved the extracted hash into a text file.
5. Used the RockYou wordlist for a dictionary-based recovery exercise.
6. Recovered the password using John the Ripper.
7. Verified the recovered password by opening the protected PDF.

### Commands Used

**Check John the Ripper version:**
```bash
john --version
```

**Extract PDF hash:**
```bash
perl /usr/share/john/pdf2john.pl "My Locked PDF1.pdf" > hash1.txt
```

**Perform dictionary attack:**
```bash
john --format=PDF --wordlist=/usr/share/wordlists/rockyou.txt hash1.txt
```

**Display recovered password:**
```bash
john --show --format=PDF hash1.txt
```

### Key Observations

- Successfully extracted the PDF password hash.
- Performed a dictionary-based password recovery exercise.
- Recovered the password.
- Verified successful access to the protected PDF.

## Module 2: Password Cracking with NetworkWalks Tools (W3-PM2)

Performed password recovery using NetworkWalks online Hash Calculator and Password Cracker tools.

### Tools Used

1. **NetworkWalks Hash Calculator:**  
   https://networkwalks.com/hash-calculator/

2. **NetworkWalks Password Cracker:**  
   https://networkwalks.com/password-cracker/

### Activities Performed

1. Downloaded the password-protected PDF provided for the internship task.
2. Opened the NetworkWalks Hash Calculator.
3. Used the provided exercise workflow to obtain the PDF hash.
4. Copied the extracted hash for the exercise.
5. Opened the NetworkWalks Password Cracker.
6. Submitted the hash for password recovery.
7. Retrieved the recovered password.
8. Verified the password by opening the protected PDF.

### Key Observations

- Extracted the PDF hash using the assigned tool.
- Completed the password-recovery exercise using NetworkWalks tools.
- Recovered the password.
- Verified access to the protected PDF.

## Key Outcomes

- Understood the process of PDF password hash extraction.
- Gained practical experience with John the Ripper.
- Learned dictionary-based password recovery concepts.
- Used `pdf2john` for PDF hash extraction.
- Practised the assigned NetworkWalks tools.
- Understood the importance of strong passwords.

---

# Week 04 – Mediroza General Hospital Assessment

**Project:** WK-4 – Mediroza General Hospital  
**Module:** M1 – Initial Access / Reconnaissance and assigned document-security tasks  
**Status:** In Progress / Documentation ongoing

## Objective

To conduct the assigned Week 4 assessment activities, document reconnaissance observations, review website response information, organize evidence, and complete the assigned password-recovery exercises for three password-protected PDF files.

## Target Information

| Attribute | Finding |
|---|---|
| Target organization | Mediroza Hospital |
| Domain | `medirozahospital.com` |
| DNS A record observed | `199.188.201.16` |
| Registrar observed | Namecheap |
| Domain creation date | 14 August 2026 |
| Domain expiration date | 14 August 2027 |
| DNSSEC | Unsigned |
| Web server reported | LiteSpeed |
| HTTP status observed | `200 OK` |
| Content length observed | 5,445 bytes |
| Last-Modified observed | 04 September 2026 |

*These are the recorded observations from the assessment notes/screenshots; values may change when rechecked.*

## Activities Documented

### 1. Initial Reconnaissance
- Gathered initial publicly available target information.
- Recorded domain and web presence observations.
- Organized reconnaissance notes and supporting evidence.

### 2. WHOIS Analysis
- Reviewed domain registration information.
- Recorded registrar and domain lifecycle dates.
- Checked the reported DNSSEC status.

### 3. DNS Analysis
- Recorded the DNS A record.
- Reviewed MX records.
- Identified NS records.

### 4. HTTP Response and Header Analysis
- Recorded the HTTP status and response metadata.
- Identified the web-server information reported in the response.
- Documented the observed content length and Last-Modified metadata.

### 5. Additional Reconnaissance
The Week 4 recon workspace includes notes or evidence for additional activities such as web technology detection, response and redirect review, security-header review, TLS observations, port-enumeration notes, homepage source review, login-response analysis, `robots.txt`, and sitemap review.

These activities should be documented using the actual outputs and evidence from each task.

## Assigned PDF Password-Recovery Exercises

Three password-protected PDF files were assigned as part of the Week 4 task.

| Assigned file | Task | Recorded outcome |
|---|---|---|
| `patient-report-1.pdf` | PDF password-recovery exercise | Password recovered and opening verified |
| `patient-report-2.pdf` | PDF password-recovery exercise | Password recovered and opening verified |
| `patient-report-3.pdf` | PDF password-recovery exercise | Password recovered and opening verified |

### Verification
The recovered passwords were tested by opening the corresponding PDF files.

### Privacy
The PDFs may contain sensitive patient information. The original files, recovered passwords, extracted hashes, patient details, and report contents must not be committed to this public repository. Use redacted screenshots only, after reviewing them for sensitive information.

## Tools & Technologies

- Kali Linux
- WHOIS
- DNS lookup utilities
- `curl`
- Web technology identification tools
- HTTP inspection tools
- TLS inspection utilities
- Network discovery tools
- PDF password-recovery tools
- Git
- GitHub

## Week 4 Evidence

Screenshots, notes, reports, and evidence records are organized within the Week 4 project folder. Evidence should support the documented activities and must be sanitized before public upload.

## Learning Outcomes

- Perform initial reconnaissance and maintain a baseline of observations.
- Interpret WHOIS and DNS records.
- Understand HTTP response codes and response metadata.
- Review web-server identification information.
- Explore web reconnaissance topics and organize findings.
- Practise authorized password-recovery exercises on assigned PDFs.
- Verify task outcomes.
- Maintain organized notes and screenshots.
- Recognize the importance of protecting confidential data.

## Week 4 Conclusion

Week 4 extended the practical internship work into an assigned assessment project. It reinforced reconnaissance, web-response analysis, evidence organization, technical reporting, and document-security concepts while emphasizing authorized scope and confidentiality.

---

# Skills Developed

Through the four weeks of practical activities, I developed hands-on experience in:

- Linux environment configuration
- Virtual machine networking
- NAT and DHCP configuration
- Static IP addressing
- Network troubleshooting
- Domain footprinting
- DNS enumeration
- Web technology fingerprinting
- HTTP response inspection
- WAF detection
- Network host discovery
- Nmap and Zenmap usage
- Password hash extraction concepts
- John the Ripper
- pdf2john
- Dictionary-based password recovery concepts
- PDF password-recovery exercises
- Web reconnaissance
- Basic security observation and risk analysis
- Evidence collection and technical documentation

---

# Repository Structure

```text
NETWORKWALKS-B084/
│
├── README.md
│
├── week-01/
│   ├── README.md
│   └── WK1-PM1 - Cybersecurity Lab Setup/
│       ├── README.md
│       ├── Screenshots/
│       └── shared-folder-test.txt
│
├── week-02/
│   ├── README.md
│   ├── W2-PM1 - Footprinting with Multiple Kali Tools/
│   │   ├── README.md
│   │   └── Screenshots/
│   ├── W2-PM5 - Network Scanning with Zenmap/
│   │   ├── README.md
│   │   ├── Screenshots/
│   │   └── Reports/
│   └── W2-PM-FINAL - Penetration Testing Report/
│       └── README.md
│
├── week-03/
│   ├── README.md
│   ├── W3-PM1 – Password Cracking with John the Ripper/
│   │   ├── README.md
│   │   └── Screenshots/
│   └── W3-PM2- Password Cracking with NW Tools/
│       ├── README.md
│       └── Screenshots/
│
└── week-04/
    ├── README.md
    └── WK-4 - Mediroza General Hospital/
        ├── README.md
        ├── recon/
        │   ├── 01-initial-recon.md
        │   ├── 02-whois-analysis.md
        │   ├── 03-dns-analysis.md
        │   ├── 04-http-response.md
        │   ├── 05-http-headers.md
        │   └── additional-recon-notes.md
        ├── Reports/
        │   ├── README.md
        │   ├── Report-01.md
        │   ├── Report-02.md
        │   └── Report-03.md
        ├── Screenshots/
        │   ├── Recon/
        │   └── Reports/
        └── Evidence/
            ├── evidence-index.md
            └── evidence-hashes.txt
```

*Folder names shown above are an illustrative documentation layout. Update this tree to match the repository's exact folders and filenames as the work is organized.*

---

# Learning Journey & Next Steps

These activities provided practical exposure to cybersecurity lab configuration, reconnaissance, network discovery, password security, and assessment documentation.

**Upcoming learning goals:**
- Continue hands-on security exercises in authorized environments.
- Explore vulnerability assessment techniques.
- Practise service and port enumeration in controlled labs.
- Improve network security analysis.
- Explore web application security testing.
- Develop practical cybersecurity projects.

---

## Author

**Kandharapu Dinesh**  
Cybersecurity & Penetration Testing Intern  
NetworkWalks – Batch B084

**GitHub:** [Dineshkandarapu19](https://github.com/Dineshkandarapu19)

---

*Documenting my practical cybersecurity learning journey, one project at a time.*
