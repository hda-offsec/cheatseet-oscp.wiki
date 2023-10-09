Command line for nmap 

------------------------
TCP _(scan tcp top ports xxx)_
------------------------
* nmap -sT -Pn -vvv --top-ports 300 -sV

------------------------
UDP _(scan udp top port xxx)_
------------------------
* nmap -sU -Pn -vvv --top-ports 100 -sV --version-all

------------------------
Scan NSE
------------------------
* nmap -sS -p80,443 -Pn --script default,auth,brute,discovery,vuln --script-timeout=60 -sV --version-all -T5 -vvv 192.168.190.0/27
* sudo nmap -p80 --script=http-enum 192.168.50.20

------------------------
Scan Reverse lookup
------------------------
* nmap -sU -p53 --open 10.11.1.* nmap -sn -iL hosts.txt --dns-server 10.11.1.220

------------------------
Explication des options 
------------------------
-sV (récupération de la bannière).
