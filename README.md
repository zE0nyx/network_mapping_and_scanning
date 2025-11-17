# network_mapping_and_scanning
Just some basic mapping stuffs

Objetive: Discovering Open ports on Local network and understand Network Exposure.
Tools Used: Nmap, Wireshark


1. Started with checking local IP using `ifconfig` command.
  ![Image 1](Assets/2025-11-17_03-46.png)
2. Got the local IP address `192.168.0.105`. Then checked the host rechability using the `ping` command.
  ![Image 2](Assets/2025-11-17_03-47.png)
3. Once the reachability is confirmed, `nmap` is used to perform a TCP SYN (Stealth) Scan. 
Note:
    The idea behind this scan is to send SYN packets to the destination port and waiting for response SYN/ACK for open port or RST for a closed port. It does not completes the full TCP handshake hence the connection remains incomplete.
  ![Image 3](Assets/2025-11-17_03-54.png)
4. Once the responses are revcieved once, `Wireshark` is booted to check the packet exchange and the same nmap scan is repeated once more.
5. On wireshark dashboard lots of requests and responses packet exchange report is trapped. The responses to look out contains `'[SYN, ACK]'`, which denotes a successful incomplete request.
  ![Image 4](Assets/2025-11-17_04-38.png)
All the basic information like: time taken, source IP, destination IP, protocol used and the connection state all is given here.
6. Checking one such request's 'Transmission Control Protocol,' part tells a lot about that response and state of that request.
   ![Image 5](Assets/2025-11-17_04-39.png)
7. The '[SYN, ACK]: Present' explains that the requested port is present but no ACK is sent back in that communication. 
8. Further investigation into Internet Protocol Version 4, give out information about source and destination addresses.
   ![Image 6](Assets/2025-11-17_04-43.png)

9. Back to the nmap results, the 'SERVICES' will list all the services running or the common services that are used in those open ports. 
The given services are:
    - ssh (Secure Shell): Used to establish a secure connection between client and server.
    - domain (Domain Name System: DNS) : Phonebook of the internet, maps IPs to their domain names.
    - http (HyperText Transfer Protocol) : Load and transfer information between client and web server.
    - https (HyperText Transfer Protocol Secure): Cryptographically encrypted version of HTTP.
    - upnp (Universal Plug and Play): Used in devices in local network to automatically detect and establish connections between them without further configurations.
    - msrpc (Microsoft Remote Procedural Call) : It makes the process running on one computer (client machine) execute a function or service on another computer (server) like on a local machine.
    - netbios-ssn : Basically used in file and printer sharing.
    - microsoft-ds: It is a Server Message Block (SMB) service.Primary way windows machines shares files, printers and communicate for diretory services accross network.
    - mysql: It is a database system used to store, retrieve and manage structured data efficiently.

Potential Vulnerabilities:
1. The service 'mysql' given out as an active service running can cause serious vulnerability if weak credentials are used in the backend.
2. The port 135/445 is open which gives a possiblity of SMB based vulnerabilities in the backend if not secured enough.
3. The port 80 and 443 can contain many unvalidated endpoints if a webserver is hosted on that.
