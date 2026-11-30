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
| **Milestone covered** | **M3:Attack (Cracking)** **M1:Website Attack** **M2:Decrypting Retrieved files** **M4:Pentest Report** 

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
| whatweb              | Fingerprint web technologies (server, CMS, plugins, IP).         |
| curl -I              | Read the HTTP response headers of the website.                   |
| wafw00f              | Detect whether a Web Application Firewall protects the site.     |
| Zenmap (Nmap GUI)    | Scan the obtained IP for available open Ports                    |
| gobuster             | Find the hidden directories on the server of target website.     |
| Nikto                | Using for Scanning of the webserver or the files left open or accessible|                          
| OWASP ZAP            | Finding Vulnerabilities  testing multiple security flaws in Web Application|                       


# 4. Activities Performed

## 4.1 Footprinting & Reconnaissance

I performed reconnaissance against the `medirozahospita.com` domain using six Kali Linux tools: **WhatWeb, Nslookup, Curl, Wafw00f**. Each tool was used to collect a different type of information about the target.

First, I used **WHOIS** to obtain publicly available domain registration information and identify the domain’s name servers. The results provided information about the domain registration and hosting infrastructure.

I then used **WhatWeb** to identify technologies used by the website. The results identified **openresty/1.31.1.1** and **X-Frane-Options**, along with other information exposed by the website.

Using **Nslookup**, I resolved the domain name to its IP address. The provided result identified **199.188.201.16**.

I used **Curl** with the `-I` option to inspect the HTTP response headers. This provided additional information about the web application and exposed.

Next, I used **Wafw00f** to determine whether a Web Application Firewall was protecting the website. The result identified **Lightspeed(Lightspeed Technologies)**.


## 4.2 Network Scanning with Zenmap

For the second activity, I used **Zenmap** to perform ports discovery on the target IP address of the Web applications

I first nmap to determine the numbers of the open port available of the identified IP address an the services offerd by the open ports of the Web application IP address.

The example useful open ports available of **199.188.201.16** with the services

- `53  - DNS service port`   
- `80  - Http Service port`
- `433 - Https Service port`
- `21  - FTP File transfer Protocol`
- `26 - TFTP Trivial File transfer Protocol`


## 4.3 Web Directories Sub Directories Brute forcing with Gobuster

For Website Application in order to find the directories and subdirectories which are hidden under the web application a Kali tool called **gobuster** used thru brute forcing by using the wordlists of the common directories/subdirectories to scan on the  target website Application
Several Web Application directories were discovered by which contain some information about the website and the internal accessible login forms,

## 4.4 Web Application attack  with OWASPZAP Appplication

For Website Application attack were launched to determine the flaws in security system of the website application 
Several Web Application login forms were determined that can be exploited easily by attacker using the **SQL injection** and gaining access to the login accounts which may contain some senstive information ,

# 5. Risk Analysis / Impact

Based on the information collected during the footprinting and network scanning activities, I identified the following potential risks.

| **\#** | **Risk / Finding**                           | **Evidence / Observation**                                  | **Potential Impact**                                                                                            | **Risk Level** |
|--------|----------------------------------------------|-------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|----------------|
| 1      | Web technology information exposed       | WhatWeb identified openresty/1.31.1.1 and X-Frane-Options | Attackers may use exposed technology/version information to identify software requiring further security review   | **● Medium**   |
| 2      | Server IP address identifiable               | Nslookup resolved the domain to `199.188.201.16`           | Provides information about the network location of the web service                                        | **● Low**      |
| 3      | HTTPS technical information exposed           | Curl returned HTTPS response headers and exposed | May assist technology fingerprinting and further enumeration                                                         | **● Low**      |
| 4      | WAF technology identifiable                  | Wafw00f identified Ligthspeed Technilogies)                 | Reveals information about the web application’s security architecture                                    | **● Low**      |
| 5      | Open Port Available on the Internet        | Several open exposed  ports available    | Open port may become the usefull for the attker to explore and view some files.                                                  | **●Critical**   |
| 6      | Multiple Web Application Directories | Directories and subdirectories contain sensitive information     | Unknown or unauthorized devices may potentially be present on a network                                  | **●Critical**   |
|  7    | Some of the Web login forms are vulnerable to SQL injection | Weblogin pages(*staff/Patient*) that contain sensitive information are vulnerable which can be easily exploited through  SQL injection | Unknown or unauthorized person may exploit weakness in SQL to obtain sensitive information such as Patient information/reports and staff information                                                                                                                | **●Critical**   |

**Risk level key:** ● Critical ● Medium ● Low

The risks above are observations from the footprinting and scanning exercises, were confirmed vulnerabilities in Website Application *Login pages* and Website Directories exposed.

The practical exercises primarily involved information gathering and host discovery.  exploitation and vulnerability validation was performed as part of these modules.

Therefore, the presence of information such as a software version, IP address or DNS record does not by itself mean that the system is vulnerable. 

The Vulnerabilities were found in the there are **Open Ports** exposed to the public, Website **Directories** contain the sensitive information are exposed and also the **Web-login pages** are vulnerable to attacks which attacker may use to explore the internal sensitive information.   .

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

6.  **Perform regular Open Service Ports  discovery**  
    Organizations should periodically scan their own networks to identify open service port which are exposed on the internet.

7.  **Investigate exposed web Application directories**  
    all the web application directories with sensitive information such as employee details and other members should be         maintained and accessible internally only with explicitly permission .

8.  **Maintain network documentation**  
    Network topology and device information should be documented and updated regularly.

9.  **Perform security testing with authorization**  
    Reconnaissance and scanning should only be performed against systems and networks where appropriate authorization has been provided.

# 7. Conclusion

During Week 4 of my Cybersecurity & Ethical Hacking internship, I completed practical activities covering fWebsite penetration testing.

In the footprinting activity, I used  Kali Linux tools to collect information about the target domain. I learned how WHOIS can provide domain information, WhatWeb can identify web technologies, Nslookup can resolve domain names, Curl can inspect HTTP headers, Wafw00f can identify a WAF, and Gobuster

In the network scanning activity, I used Zenmap to identify open service port on the target Web Application Ip adddres

Gobuster used to brute force in web application to find somr hidden directories and subdirectories which may contain somesensitive information about the target 

Using OWASPZAP website penetrations testing by testing the security of the website, finding the flaws int the targeted website which may become weak point to the exploiters. i.e **SQL injection**


The exercises showed me that information gathering is an important part of cybersecurity. Even before attempting to exploit a system, a security professional can learn a significant amount about an environment by carefully analyzing publicly available information and network responses.

I also learned that technical findings should be documented clearly. A good cybersecurity report should explain what was performed, what was discovered, what the observation means, what risk it may create, and what can be done to reduce that risk.

Finally, I learned that reconnaissance and scanning must always be performed within an authorized scope. These activities were completed as part of the assigned educational cybersecurity lab.

# 8. Evidences Collected

*Screenshots collected as evidence during the activities (stored in the `screenshots/` folder):*

<img width="1366" height="768" alt="1 whois mdeizora" src="https://github.com/user-attachments/assets/523185cf-0d3d-4a91-a778-ba817788fa0e" />

<img width="1366" height="768" alt="2 whatweb mediroza" src="https://github.com/user-attachments/assets/ffb484ef-583d-4893-b4ad-d28564f427f6" />

<img width="1366" height="733" alt="3 nslookup mediroza" src="https://github.com/user-attachments/assets/b1ded8fd-df41-4985-b1a4-b00f1c0fd3ac" />

<img width="1366" height="768" alt="3 1 curl mediroza" src="https://github.com/user-attachments/assets/f534f2db-e084-4f12-ac54-a1dbbbe77e12" />

<img width="1366" height="768" alt="4 Wafw00f" src="https://github.com/user-attachments/assets/3b3fd83b-6c72-45cf-9608-d1fadbae5672" />

<img width="1366" height="768" alt="5 Zen map" src="https://github.com/user-attachments/assets/0383b0bd-a142-46a3-b78b-1a2c7a5a3691" />

<img width="1366" height="768" alt="6  gobuster med" src="https://github.com/user-attachments/assets/f49189b6-7ecf-4f3c-a8b9-885915d4d105" />

<img width="1366" height="768" alt="7 1mediroza db download" src="https://github.com/user-attachments/assets/c03524cb-5e49-4617-ad34-3d4fd030a369" />

<img width="1366" height="768" alt="7 2 Database medizora" src="https://github.com/user-attachments/assets/e67a8bb8-e7be-4023-a15b-cd72180dc528" />

<img width="1366" height="768" alt="8 0 Database Mediroza" src="https://github.com/user-attachments/assets/18048344-f83b-4ac3-9604-fa0ea94fb875" />

<img width="1366" height="768" alt="8 1Stakeholders medizora" src="https://github.com/user-attachments/assets/ee5f06e6-9b76-48f4-9476-0c2ab8c38a3b" />

<img width="1366" height="768" alt="9 OWASPZAP mediroa" src="https://github.com/user-attachments/assets/46d087b3-bbe4-4f7a-a2f9-b86c306b9b55" />

<img width="1366" height="768" alt="10 SQL injectable test" src="https://github.com/user-attachments/assets/b5e996ad-6784-4424-be95-577adc168910" />

<img width="1390" height="768" alt="11  SQL injection" src="https://github.com/user-attachments/assets/aae9a222-7e13-4ab7-a035-d679e2a00db4" />

<img width="1366" height="768" alt="login" src="https://github.com/user-attachments/assets/cc6ea0f0-dc69-4074-8656-1342b9845e71" />

<img width="1366" height="768" alt="reports" src="https://github.com/user-attachments/assets/287549ea-8a59-4040-a99e-1f66cfbc3d90" />

<img width="1366" height="768" alt="pattient report 1" src="https://github.com/user-attachments/assets/ba485087-6342-48f1-8013-20f0e4c843dd" />

<img width="1366" height="768" alt="patient file 2" src="https://github.com/user-attachments/assets/4ff05ccd-f980-466e-a515-fb480d38bed1" />


<img width="1366" height="768" alt="report1" src="https://github.com/user-attachments/assets/8b81f754-3e64-4e0e-a72b-cda505164640" />


<img width="719" height="768" alt="report2" src="https://github.com/user-attachments/assets/675dc241-96c5-4eb5-b87c-0b2df99ffc4d" />



👤 Author
Datus Ekwabi
LinkedIn: www.linkedin.com/in/datus-ekwabi-43b622173
________________________________________
📌 Project Information
Program Name: Cybersecurity program at Networkwalks | Week: 04 | Repository: https://github.com/Datus20/NETWORKWALKS-DATUS-B084-WK4-PM1-PENETRATION-TESTING-REPORT
