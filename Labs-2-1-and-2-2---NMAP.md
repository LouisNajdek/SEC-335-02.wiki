## Lab 2-1

Other than using Wireshark, fping was used in the lab. It is a ping scan within nmap that uses ICMP as the level 4 protocol instead of a TCP connection.

Example usage of fping: `fping 192.168.4.240`





## Lab 2-2

The first discovery I tried beyond the default was nmap -sS -T4 192.168.4.240/28. Since ICMP may have been blocked on some hosts, I tried doing a SYN scan which is the -sS part. The -T4 is a fast scan, which was recommended for scans where ICMP may be blocked. 

-iL - Used to scan from a file, such as a text file full of IPs. It's usage could be "nmap -sS -T3 targets.txt"

-p - Used to scan a specific port or port range. An example would be "nmap -p 80 192.168.4.251". 

-sP - skip port scan

-sV - Used to detect services. An example from the lab was scanning specific ports, a possible command being "nmap -sV -p 80 192.168.4.251", which would scan the services on port 80. 

-O - Used to detect the operation system used. Is not always accurate. 