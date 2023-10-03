Welcome to the cheatseet-oscp wiki!

Information Gathering

**Enumération DNS** (Entry)
NS : Nom de serveur
R : IPV4
AAAA : IPV6
MX : Serveur de mail
PTR : Recherche inversée 
CNAME : non canonique
TXT : info pour vérification de service etc…

**Command host **
host www.example.com 
Donne le nom de domaine principal associé à l'IPv4/v6.
> host -t (-t = option -> NS, MX, TXT etc…)
Exemple : host -t TXT example.com
Exemple : htost -t MX example.com (Affiche les serveur mx + leur priorité). 

**DNS Recon**
dnsrecon (option -d pour préciser le domaine, -t pour le type d’énumération). 
Exemple : dnsrecon -d example.com -t std
Exemple : dnsrecon -d example.com -D ~/list.txt -t brt (brt pour brute, -d pour spécifier un fichier. 

DNS Enum
dnsrecon (option -d pour préciser le domaine, -t pour le type d’énumération). 
Exemple : dnsrecon -d example.com -t std
Exemple : dnsrecon -d example.com -D ~/list.txt -t brt (brt pour brute, -d pour spécifier un fichier. 
Exemple : dnsenum example.com (Affiche l'ensemble des entry dns + force le transfert de zone dns + brute force). 



Use > Google Dorks
