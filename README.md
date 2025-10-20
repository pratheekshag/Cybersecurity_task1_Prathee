0# Cybersecurity_task1_Prathee

# Task 1: Scan Your Local Network for Open Ports

# Objective
The goal of this task is to perform a scan on the local network to identify active hosts, open ports, and running services.  
This helps in understanding possible security risks.

# Tools Used
- **Nmap** – Network scanning and port enumeration  
- **Windows Command Prompt** – To run the ip address  
- **GitHub** – To upload and share the project report  

# Steps Performed

# 1) Install Nmap
Downloaded and installed **Nmap** (includes **Zenmap**) from the official website:  

---

# 2) Identify Local IP Range
Opened **Command Prompt** and ran:
ipconfig

# 3) Run Nmap Scan
TCP SYN scan -> nmap -sS 192.168.1.0/24

Service versions -> nmap -sV 192.168.1.0/24

# 4) Common Services and Potential Risks

| Port    | Service    | Description            | Potential Risk                          |
| ------- | ---------- | ---------------------- | --------------------------------------- |
| 21      | FTP        | File Transfer Protocol | Transmits credentials in plaintext      |
| 22      | SSH        | Secure Shell           | Brute-force or outdated SSH versions    |
| 23      | Telnet     | Remote Access          | Unencrypted communication               |
| 80/443  | HTTP/HTTPS | Web services           | Vulnerabilities in web servers          |
| 139/445 | SMB        | File Sharing           | Exploitable by malware (e.g., WannaCry) |
| 3389    | RDP        | Remote Desktop         | Risk of unauthorized remote access      |
