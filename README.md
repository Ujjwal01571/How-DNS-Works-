
🌐 DNS (Domain Name System) – How It Works


DNS (Domain Name System) is the Internet's phonebook. It translates a human-readable domain name (e.g., www.google.com) into an IP address (e.g., 142.250.x.x) so computers can locate and communicate with web servers.



⚙️ How DNS Works

1. User Request
The user enters a domain name (e.g., www.example.com) into the browser.
2. Cache Lookup
The browser and operating system check their local DNS cache. If the IP address is found, it is used immediately.
3. Recursive Resolver
If no cached record exists, the request is sent to a Recursive DNS Resolver (usually provided by an ISP or a public DNS service).
4. Root DNS Server
The resolver queries a Root DNS Server, which directs it to the appropriate Top-Level Domain (TLD) server.
5. TLD Server
The TLD server (such as .com or .org) identifies the Authoritative DNS Server for the requested domain.
6. Authoritative DNS Server
The authoritative server returns the correct IP address associated with the domain.
7. Website Connection
The resolver sends the IP address back to the browser, which then establishes a connection with the web server and loads the website.



🔐 Key Points

Converts Domain Name → IP Address
Uses Port 53 (UDP/TCP)
Improves performance through DNS Caching
Follows the hierarchy: Browser → OS → Resolver → Root → TLD → Authoritative Server
Essential for accessing websites quickly and efficiently.