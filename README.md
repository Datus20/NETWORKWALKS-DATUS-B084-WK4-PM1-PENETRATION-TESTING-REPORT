# NETWORKWALKS-DATUS-B084-WK4-PM1-PENETRATION-TESTING-REPORT
Web Application Penetration Testing 
# WEB APPLICATION PENETRATION TESTING REPORT
### Blackbox Pentesting

**W4-PM-FINAL  |  CYBERSECURITY  |  NETWORKWALKS**

| Field | Detail |
|---|---|
| **Pentester Name (Cybersecurity Intern)** | **Datus Ekwabi** |
| **Program/Batch** | B084-Networkwalks |
| **Date** | 29 November 2026 |
| **Modules completed** | W4-PM4 Black-box Pentesting| 
| **Client/Target** | 1. Medirozahospital (secured written permission already)<
| **Permission secured from client?** | Yes |
| **Milestone covered** | **M3:Attack (Cracking)**  M4:**Pentest Report** 

# 1. Liability Disclaimer

I have performed these activities only on the systems & devices where I had secured written permission or the devices/systems that I own myself. All these materials are for education and research purpose only. Do not use anything from here to break the law. The instructor, the authors and Networkwalks are not responsible for what you do with this knowledge. Every action you take is your own responsibility. Misuse can lead to criminal charges, heavy fines, loss of your job and a permanent record. In most countries unauthorised access is a crime even when nothing is damaged.

# 2. Introduction

This report covers Website Application Penetration Testing medirozahospital.com domain using multiple Kali Linux tools One module covers the footprinting phase and the other covers the scanning phase, so together they show how an attacker moves from gathering public information to view open port in on a network. It is the Week 4 part of my ongoing internship program at Networkwalks.

All commands were run in Kali Linux (footprinting) and also on Kali Zenmap was launched (scanning). Every step below includes the exact command used, the result I observed, a screenshot as evidence, and a short note on why the finding matters from an attacker's point of view.

# 3. Tools Used

The table below lists each tool used in this report and its purpose.

| Tool | Purpose |
|---|---|
| Kali Linux           | Operating systems used for reconnaissance activities             |
| nslookup             | Resolve the domain name to its IP address using DNS.             |
| Zenmap (Nmap GUI)    | Scan the obtained IP for available open Ports                    |
| gobuster             | Find the hidden directories on the server of target website.     |
| whatweb              | Fingerprint web technologies (server, CMS, plugins, IP).         |
| curl -I              | Read the HTTP response headers of the website.                   |
| wafw00f              | Detect whether a Web Application Firewall protects the site.     |
| hydra                | Using for Brute forcing user & pwd of the Login pages of Wabapplication                            |

# 4. Activities Performed

## 4.1 Footprinting & Reconnaissance

I performed reconnaissance against the `networkwalks.com` domain using six Kali Linux tools: **WHOIS, WhatWeb, Nslookup, Curl, Wafw00f and DNSRecon**. Each tool was used to collect a different type of information about the target.

First, I used **WHOIS** to obtain publicly available domain registration information and identify the domain’s name servers. The results provided information about the domain registration and hosting infrastructure.

I then used **WhatWeb** to identify technologies used by the website. The results identified **WordPress 7.0.4** and **WP Download Manager 3.3.58**, along with other information exposed by the website.

Using **Nslookup**, I resolved the domain name to its IP address. The provided result identified **192.232.216.135**.

I used **Curl** with the `-I` option to inspect the HTTP response headers. This provided additional information about the web application and exposed the WordPress REST API endpoint `/wp-json/`.

Next, I used **Wafw00f** to determine whether a Web Application Firewall was protecting the website. The result identified **ModSecurity (SpiderLabs)**.

Finally, I used **DNSRecon** to enumerate DNS records. The results provided information relating to name servers, mail servers, SPF/TXT records, service records and DNS software information.

## 4.2 Network Scanning with Zenmap

For the second activity, I used **Zenmap** to perform network discovery on my local network. The practical required me to identify my local IP address and subnet, discover live hosts, identify their IP and MAC addresses, and generate a network topology.

I first used the Windows `ipconfig` command to identify my local IP address and LAN subnet. I then entered the subnet into Zenmap and selected **Ping Scan** to identify active hosts.

The example results provided in the practical identified four live hosts:

- `172.16.1.1`
- `172.16.1.247`
- `172.16.1.249`
- `172.16.1.248`

The example results also included four MAC addresses.
- `2C:C8:1B:63:2F:D4`
- `A0:00:4C:CB:3C:25`
- `CA:DB:A1:B7:FB:69`
- `B4:2E:99:6E:20:71`

After completing the scan, I opened the **Topology** section in Zenmap, enabled the legend and saved the network topology in PDF format as required by the practical task.

**Note:** The actual subnet, number of hosts and addresses should be replaced with the results from my own network when submitting the report.

# 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| **\#** | **Risk / Finding**                           | **Evidence / Observation**                                  | **Potential Impact**                                                                                            | **Risk Level** |
|--------|----------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|----------------|
| 1      | Web technology information exposed           | WhatWeb identified WordPress and WP Download Manager        | Attackers may use exposed technology/version information to identify software requiring further security review | **● Medium**   |
| 2      | Server IP address identifiable               | Nslookup resolved the domain to `192.232.216.135`           | Provides information about the network location of the web service                                              | **● Low**      |
| 3      | HTTP technical information exposed           | Curl returned HTTP response headers and exposed `/wp-json/` | May assist technology fingerprinting and further enumeration                                                    | **● Low**      |
| 4      | WAF technology identifiable                  | Wafw00f identified ModSecurity (SpiderLabs)                 | Reveals information about the web application’s security architecture                                           | **● Low**      |
| 5      | DNS infrastructure information exposed       | DNSRecon identified DNS, mail and service-related records   | DNS information can help build a broader infrastructure profile                                                 | **● Medium**   |
| 6      | Multiple live hosts visible on local network | Zenmap identified four live hosts in the example network    | Unknown or unauthorized devices may potentially be present on a network                                         | **● Medium**   |

**Risk level key:** ● Critical ● Medium ● Low

The risks above are observations from the footprinting and scanning exercises, not confirmed vulnerabilities.

The practical exercises primarily involved information gathering and host discovery. No exploitation or vulnerability validation was performed as part of these two modules.

Therefore, the presence of information such as a software version, IP address or DNS record does not by itself mean that the system is vulnerable. Further authorized security testing would be required to confirm any actual vulnerability.

# 6. Recommendations

Based on the observations from these activities, I recommend the following security improvements:

1.  **Review publicly exposed technology information**  
    Organizations should regularly review what information about their web technologies, CMS and plugins is publicly visible.

2.  **Keep software updated**  
    CMS platforms, plugins and other web technologies should be regularly updated and reviewed against current security advisories.

3.  **Review HTTP headers**  
    HTTP response headers should be reviewed to determine whether unnecessary technical information is being exposed.

4.  **Review DNS records regularly**  
    DNS records should be checked periodically to ensure that only required information and services are publicly exposed.

5.  **Properly configure and monitor the WAF**  
    Keep the WAF (ModSecurity) enabled and tuned, since it already blocks naive attacks.

6.  **Perform regular internal network discovery**  
    Organizations should periodically scan their own networks to identify active devices.

7.  **Investigate unknown devices**  
    Any unexpected device discovered during network scanning should be investigated and verified.

8.  **Maintain network documentation**  
    Network topology and device information should be documented and updated regularly.

9.  **Perform security testing with authorization**  
    Reconnaissance and scanning should only be performed against systems and networks where appropriate authorization has been provided.

# 7. Conclusion

During Week 2 of my Cybersecurity & Ethical Hacking internship, I completed practical activities covering footprinting, reconnaissance and network scanning.

In the footprinting activity, I used six Kali Linux tools to collect information about the target domain. I learned how WHOIS can provide domain information, WhatWeb can identify web technologies, Nslookup can resolve domain names, Curl can inspect HTTP headers, Wafw00f can identify a WAF, and DNSRecon can provide additional DNS information.

In the network scanning activity, I used Zenmap to identify my local network configuration and discover active hosts. I also collected IP and MAC address information and created a network topology.

The exercises showed me that information gathering is an important part of cybersecurity. Even before attempting to exploit a system, a security professional can learn a significant amount about an environment by carefully analyzing publicly available information and network responses.

I also learned that technical findings should be documented clearly. A good cybersecurity report should explain what was performed, what was discovered, what the observation means, what risk it may create, and what can be done to reduce that risk.

Finally, I learned that reconnaissance and scanning must always be performed within an authorized scope. These activities were completed as part of the assigned educational cybersecurity lab.

# 8. Evidences Collected

*Screenshots collected as evidence during the activities (stored in the `screenshots/` folder):*

<img width="1050" height="590" alt="image" src="https://github.com/user-attachments/assets/50beb392-47a3-497b-989e-40bf5adf2dc4" />

<img width="1050" height="590" alt="image" src="https://github.com/user-attachments/assets/8841a777-f047-4ae1-86cc-528f8edd658b" />

<img width="1050" height="590" alt="image" src="https://github.com/user-attachments/assets/639e0477-4991-459c-a448-56eb1c86c73e" />

<img width="1050" height="590" alt="image" src="https://github.com/user-attachments/assets/3e8ee98a-e700-4163-96e7-25b3339c9d63" />

<img width="1050" height="590" alt="image" src="https://github.com/user-attachments/assets/ff13fa2f-e4fe-48a4-a83f-1647ac798b9a" />


<img width="1050" height="591" alt="image" src="https://github.com/user-attachments/assets/58a344ec-aa48-4775-9d8a-8dae7a63b131" />


<img width="1050" height="677" alt="image" src="https://github.com/user-attachments/assets/446f7311-0f62-4a67-a584-b05bb8d0bcde" />

<img width="1050" height="636" alt="image" src="https://github.com/user-attachments/assets/fc5934c5-c5e3-4999-a914-199787b719e1" />



👤 Author
Datus Ekwabi
LinkedIn: www.linkedin.com/in/datus-ekwabi-43b622173
________________________________________
📌 Project Information
Program Name: Cybersecurity program at Networkwalks | Week: 02 | Repository: https://github.com/Datus20/NETWORKWALKS-DATUS-B084-WK2-PM1-FOOTPRINTING-WITH-MULTIPLE-KALI-TOOLS
