# ACTIVE FOOTPRINTING
Name:AHMAD AZFAR BIN MOHMMAD
Class / Course: L01-B04

TARGET SETUP
Target Selected: Metasploitable 2
Target IP Address: 192.168.1.3
Network Mode: Host-Only / Internal Virtual Network

Own Hosts (Attacker)
Operating System: kali linux
Attacker IP Address: 192.168.1.4
Network Configuration: Same isolated Host-Only

Step 1-check the ip address of my target
<img width="675" height="328" alt="image" src="https://github.com/user-attachments/assets/ddcb80f0-325e-46ae-af22-4dcbf6bc19cb" />

step 2- make sure i can ping the metasploitable 2 from my kali linux
<img width="580" height="192" alt="image" src="https://github.com/user-attachments/assets/3a28a1bf-cf07-4d9f-b6be-0a1977e8e0c5" />

1.Web Port & Service Banner Footprinting (nmap)
Probe ports 80 and 443 directly to identify open web ports, service names, and server versions
<img width="781" height="348" alt="image" src="https://github.com/user-attachments/assets/a129736c-b553-4ebb-abc6-95968918249e" />
What the Activity Does: Sends TCP connection probes to ports 80 and 443 and analyzes service banner responses to identify which web protocols are listening and which software versions are running.

What the Findings Mean:

Open Web Ports: Confirms whether HTTP (80) and/or HTTPS (443) are reachable on the target host without probing unrelated services.

Server Version Disclosure: Identifying Apache httpd 2.2.8 reveals an outdated web server branch, helping you focus testing on HTTP/1.1 behavior, default pages, and hosted web applications rather than guessing blind.

2. HTTP Response Header & Server Fingerprinting (curl)
Send an active HTTP request to inspect server headers, PHP version disclosures, cookies, and authentication redirects
<img width="1256" height="1131" alt="image" src="https://github.com/user-attachments/assets/89d3beac-61ae-4412-af44-331abd85fd68" />
<img width="883" height="401" alt="image" src="https://github.com/user-attachments/assets/90a926fe-402c-4b60-b4e4-22b7824ab7d1" />
What the Activity Does: Issues a live HTTP request and follows redirects while printing response headers, status codes (302, 200), and cookies.

What the Findings Mean:

Technology Stack Clues: Headers such as Server and X-Powered-By (e.g., PHP version) show how requests are processed behind the web server.

Session & State Handling: Seeing Set-Cookie values (such as PHPSESSID and security) shows how session state is tracked and whether basic cookie attributes or login redirects are active.

3. Web Directory & Application Path Enumeration (gobuster or ffuf)
Actively request common paths on port 80 to map accessible directories and applications such as /dvwa/, /mutillidae/, and /phpMyAdmin/.
<img width="766" height="569" alt="image" src="https://github.com/user-attachments/assets/bee4c977-5ec4-4703-bb78-d6d8b8b53d8f" />
What the Activity Does: Systematically requests common directory, file, and script names against the web root to discover unlinked or hidden paths based on HTTP status codes (200, 301, 302, 403).

What the Findings Mean:

Attack Surface Mapping: Uncovers application folders like /dvwa/, /mutillidae/, or /phpMyAdmin/ that are not obvious from a single landing page.

Access vs. Restriction Signals: Distinguishes publicly reachable pages (200/302) from restricted or protected paths (401/403), narrowing down where authentication or input flaws may exist

4.HTTP Method & Option Discovery (nikto or curl)
Query allowed HTTP methods and check web server configuration/CGI exposure on port 80.
<img width="668" height="633" alt="image" src="https://github.com/user-attachments/assets/b6e89c64-04cd-4f11-9bb6-2cece4564eb8" />
<img width="1265" height="860" alt="image" src="https://github.com/user-attachments/assets/8842ecfe-92cf-45ea-988f-f7ff109f9c23" />

What the Activity Does: Queries which HTTP methods (GET, POST, OPTIONS, TRACE, etc.) the server advertises and runs web server checks for common misconfigurations, default files, or known server quirks.

What the Findings Mean:

Allowed Request Verbs: Shows how endpoints expect data to be submitted (for example, GET query strings vs. POST form bodies) and whether risky methods are exposed.

Configuration Weaknesses: Highlights server-level exposure—such as directory listings, verbose error pages, or known issues on legacy stacks—that can assist later vulnerability validation.

5. Simple Endpoint & Parameter Check (curl on a Target Page)
Request a target page (such as /dvwa/login.php) and filter its HTML for form and input parameter names
<img width="1233" height="132" alt="image" src="https://github.com/user-attachments/assets/9c5b7ada-cc9f-4b4b-b5f4-72f8cbf4e3c3" />
What each part does:

curl -s http://<TARGET_IP>/dvwa/login.php: Fetches the page HTML quietly (-s hides progress bars) without needing a browser proxy or cookie setup.

| grep -iE "form|input|name=": Filters the output to show form tags and input field names (such as username and password) so you can spot input entry points quickly.





