Scan SYN (-sS) :

Envoie un paquet SYN pour initier une connexion.
Si le port est ouvert, il répond avec un SYN-ACK.
Si le port est fermé, il répond avec un RST.
Cette méthode est souvent bloquée par les pare-feu, car elle tente de créer une connexion.


Scan Connect (-sT) :

Utilise la fonction de connexion du système d'exploitation pour établir une connexion complète (SYN, SYN-ACK, ACK).
Plus facile à détecter et à bloquer par les systèmes de sécurité, car il établit une connexion complète.


TCP ACK Scan (-sA)
Le scan TCP ACK est différent :

Fonctionnement :

Envoie un paquet TCP avec uniquement l'indicateur ACK (acknowledgment).
Ne tente pas d'établir une nouvelle connexion, mais semble faire partie d'une connexion déjà existante.
Si le port est fermé ou ouvert, l'hôte répond généralement avec un paquet RST (reset).

Scan furtif nmap ids, ips evasion

sudo nmap -sSU -f --scan-delay 500ms -D RND:10 -g 53 --script=dns-service-discovery,dns-nsid -v -T2 -p 53 TARGET

* -sSU : Utilise un scan SYN/UDP combiné pour détecter les services TCP et UDP.
* -f : Fragmente les paquets pour éviter la détection.
* --scan-delay 500ms : Ajoute un délai entre les paquets pour réduire les risques de détection.
* -D RND:10 : Utilise des adresses IP leurres pour masquer l'adresse IP réelle.
* -g 53 : Spécifie un port source de 53.
* --script=dns-service-discovery,dns-nsid : Utilise des scripts Nmap pour découvrir des informations sur le service DNS et la version du serveur.
* -v : Mode verbeux pour afficher plus de détails pendant le scan.
* -T2 : Utilise un timing modéré pour réduire les risques de détection.
* -p 53 : Scanne spécifiquement le port 53.

sudo nmap -sA -f --scan-delay 500ms -D RND:10 -g 53 -O -v -T2 -p 80 --script http-headers TARGET