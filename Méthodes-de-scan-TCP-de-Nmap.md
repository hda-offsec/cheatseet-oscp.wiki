<h1>🛠️ Nmap – Méthodes de scan TCP & Cheatlist complète</h1>
<p>Nmap est l’outil de référence pour l’analyse réseau, la détection de services, et l’identification de vulnérabilités.<br />
Cette page synthétise tous les modes de scan TCP, les options avancées, l’utilisation des scripts NSE, les incompatibilités d’arguments et fournit des exemples concrets pour les pentests OSCP.</p>
<hr />
<h2>📋 Tableau des principaux scans TCP Nmap</h2>

Type de Scan | Commande | Description | Détection | Avantages | Limites
-- | -- | -- | -- | -- | --
SYN Scan | -sS | Envoie SYN, analyse la réponse SYN/ACK/RST. Scan furtif, n’établit pas de connexion complète. | Moyenne | Rapide, discret, par défaut root | Bloqué par certains firewalls
Connect Scan | -sT | Utilise connect() du système, établit une connexion complète (SYN, SYN-ACK, ACK). | Haute | Utilisable sans root | Facilement détecté
ACK Scan | -sA | Envoie des paquets ACK, détecte les règles de filtrage/firewall. | Basse | Identifie les ports filtrés | Ne détecte pas les ports ouverts
FIN Scan | -sF | Envoie des paquets FIN, détecte les ports ouverts sur certains OS. | Faible | Contourne certains filtres | Inefficace sur Windows
XMAS Scan | -sX | Envoie paquets avec flags FIN, URG, PSH. | Faible | Contourne certains filtres | Inefficace sur Windows
NULL Scan | -sN | Envoie paquets sans flag TCP. | Faible | Contourne certains filtres | Inefficace sur Windows
Window Scan | -sW | Analyse la taille de la fenêtre TCP pour déterminer l’état du port. | Moyenne | Info supplémentaire | Support limité
Idle Scan | -sI | Utilise un hôte “zombie” pour un scan ultra-furtif. | Très faible | Extrêmement discret | Complexe à mettre en œuvre
TCP Maimon Scan | -sM | Variante du FIN scan, exploite une faille TCP. | Faible | Contourne certains filtres | Peu utilisé


<hr />
<h2>📝 Exemples de scans OSCP</h2>
<ul>
<li><p><strong>Scan rapide top 1000 ports</strong></p>
<pre><code class="language-bash">nmap -sS -Pn -T4 <target>
</code></pre>
</li>
<li><p><strong>Scan complet tous ports</strong></p>
<pre><code class="language-bash">nmap -sS -Pn -p- -T4 <target>
</code></pre>
</li>
<li><p><strong>Scan version + scripts vulnérabilités</strong></p>
<pre><code class="language-bash">sudo nmap -sS -sV --script vuln <target>
</code></pre>
</li>
<li><p><strong>Scan UDP</strong></p>
<pre><code class="language-bash">sudo nmap -sU -Pn <target>
</code></pre>
</li>
<li><p><strong>Scan avec export greppable pour parsing</strong></p>
<pre><code class="language-bash">nmap -sS -oG resultat.txt <target>
</code></pre>
</li>
</ul>
<hr />
<h2>🎯 Conseils & Astuces</h2>
<ul>
<li><p>Utiliser <code>-T4</code> pour accélérer les scans (attention aux IDS/IPS)</p>
</li>
<li><p>Toujours commencer par un scan rapide, puis approfondir</p>
</li>
<li><p>Penser à l’export pour automatiser le parsing des résultats</p>
</li>
<li><p>Utiliser les scripts NSE pour détecter rapidement des failles</p>
</li>
<li><p>Sur les environnements sensibles, privilégier la discrétion (<code>-T2</code>, <code>-f</code>, IP leurres)</p>
</li>
</ul>
<hr />
<h2>🔗 Ressources utiles</h2>
<ul>
<li><p><a href="https://nmap.org/book/man-briefoptions.html">Nmap Reference Guide</a></p>
</li>
<li><p><a href="https://nmap.org/nsedoc/">Nmap NSE Script Index</a></p>
</li>
<li><p><a href="https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Methodology%20and%20Tools/Nmap">PayloadAllTheThings – Nmap</a></p>
</li>
</ul>
<hr />
<p><em>Complète cette page avec tes propres cas d’usage, astuces, ou résultats de scan lors de ta préparation OSCP !</em></p>
# 🛠️ Nmap – Méthodes de scan TCP & Cheatlist complète

Nmap est l’outil de référence pour l’analyse réseau, la détection de services, et l’identification de vulnérabilités.  
Cette page synthétise tous les modes de scan TCP, les options avancées, l’utilisation des scripts NSE, les incompatibilités d’arguments et fournit des exemples concrets pour les pentests OSCP.

---

## 📋 Tableau des principaux scans TCP Nmap

| **Type de Scan**        | **Commande**             | **Description**                                                                                  | **Détection**       | **Avantages**                       | **Limites**                      |
|------------------------|--------------------------|--------------------------------------------------------------------------------------------------|---------------------|--------------------------------------|-----------------------------------|
| **SYN Scan**           | `-sS`                    | Envoie SYN, analyse la réponse SYN/ACK/RST. Scan furtif, n’établit pas de connexion complète.    | Moyenne             | Rapide, discret, par défaut root     | Bloqué par certains firewalls     |
| **Connect Scan**       | `-sT`                    | Utilise connect() du système, établit une connexion complète (SYN, SYN-ACK, ACK).                | Haute               | Utilisable sans root                 | Facilement détecté                |
| **ACK Scan**           | `-sA`                    | Envoie des paquets ACK, détecte les règles de filtrage/firewall.                                 | Basse               | Identifie les ports filtrés          | Ne détecte pas les ports ouverts  |
| **FIN Scan**           | `-sF`                    | Envoie des paquets FIN, détecte les ports ouverts sur certains OS.                               | Faible              | Contourne certains filtres           | Inefficace sur Windows            |
| **XMAS Scan**          | `-sX`                    | Envoie paquets avec flags FIN, URG, PSH.                                                         | Faible              | Contourne certains filtres           | Inefficace sur Windows            |
| **NULL Scan**          | `-sN`                    | Envoie paquets sans flag TCP.                                                                    | Faible              | Contourne certains filtres           | Inefficace sur Windows            |
| **Window Scan**        | `-sW`                    | Analyse la taille de la fenêtre TCP pour déterminer l’état du port.                              | Moyenne             | Info supplémentaire                  | Support limité                    |
| **Idle Scan**          | `-sI <zombie>`           | Utilise un hôte “zombie” pour un scan ultra-furtif.                                              | Très faible         | Extrêmement discret                  | Complexe à mettre en œuvre        |
| **TCP Maimon Scan**    | `-sM`                    | Variante du FIN scan, exploite une faille TCP.                                                   | Faible              | Contourne certains filtres           | Peu utilisé                       |

---

## 🔥 Commandes Nmap avancées

### Scan SYN + UDP
```bash
sudo nmap -sS -sU <target>
```
### Scan furtif & évasion IDS/IPS
```bash
sudo nmap -sS -f --scan-delay 500ms -D RND:10 -g 53 -T2 <target>
```
- `-f` : Fragmentation des paquets
- `--scan-delay` : Délai entre paquets
- `-D RND:10` : IP leurres
- `-g 53` : Port source 53 (DNS)
- `-T2` : Timing modéré

### Scan de version & OS
```bash
nmap -sS -A -O -sV <target>
```
- `-A` : Détection OS, version, script, traceroute
- `-O` : Détection OS
- `-sV` : Détection version des services

### Scan sur un port précis
```bash
nmap -sS -p 80,443,8080 <target>
```

### Export des résultats
```bash
nmap -oN resultat.txt -oG resultat.grep <target>
```
- `-oN` : Format normal
- `-oG` : Format greppable

---

## 🧩 Scripts NSE (Nmap Scripting Engine)

NSE permet d’automatiser la détection de vulnérabilités, l’énumération de services, etc.

### Utiliser un script
```bash
nmap --script <nom_du_script> <target>
```
Exemples :
- `--script vuln` : Détection de vulnérabilités courantes
- `--script http-enum` : Enumération des répertoires/fichiers HTTP
- `--script smb-enum-shares` : Enumération des partages SMB
- `--script ftp-anon` : Test accès FTP anonyme
- `--script dns-service-discovery` : Découverte des services DNS

### Lister tous les scripts disponibles
```bash
ls /usr/share/nmap/scripts/
```

### Utiliser plusieurs scripts
```bash
nmap --script "http-headers,ssl-heartbleed" <target>
```

### Utiliser une catégorie
```bash
nmap --script default <target>
nmap --script safe <target>
nmap --script intrusive <target>
```

---

## 🛑 Arguments incompatibles (Résumé)

| **Argument 1** | **Argument 2** | **Explication**                                  |
|----------------|----------------|--------------------------------------------------|
| `-sS`          | `-sT`          | SYN scan nécessite root, connect scan non, ils ne peuvent pas être combinés |
| `-sS`          | `-sF/-sX/-sN`  | Un seul mode de scan TCP à la fois               |
| `-O`           | `-sU`          | OS scan incompatible avec scan UDP seul           |
| `-Pn`          | `-PE/-PP/-PM`  | Pas de ping si `-Pn` activé                      |
| `-T0`          | `--scan-delay` | Timing le plus lent, inutile de combiner         |
| `-f`           | `--data-length`| Fragmentation et ajout de données incompatibles  |

---

## 📝 Exemples de scans OSCP

- **Scan rapide top 1000 ports**
  ```bash
  nmap -sS -Pn -T4 <target>
  ```
- **Scan complet tous ports**
  ```bash
  nmap -sS -Pn -p- -T4 <target>
  ```
- **Scan version + scripts vulnérabilités**
  ```bash
  sudo nmap -sS -sV --script vuln <target>
  ```
- **Scan UDP**
  ```bash
  sudo nmap -sU -Pn <target>
  ```
- **Scan avec export greppable pour parsing**
  ```bash
  nmap -sS -oG resultat.txt <target>
  ```

---

## 🎯 Conseils & Astuces

- Utiliser `-T4` pour accélérer les scans (attention aux IDS/IPS)
- Toujours commencer par un scan rapide, puis approfondir
- Penser à l’export pour automatiser le parsing des résultats
- Utiliser les scripts NSE pour détecter rapidement des failles
- Sur les environnements sensibles, privilégier la discrétion (`-T2`, `-f`, IP leurres)

---

## 🔗 Ressources utiles

- [[Nmap Reference Guide](https://nmap.org/book/man-briefoptions.html)](https://nmap.org/book/man-briefoptions.html)
- [[Nmap NSE Script Index](https://nmap.org/nsedoc/)](https://nmap.org/nsedoc/)
- [[PayloadAllTheThings – Nmap](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Methodology%20and%20Tools/Nmap)](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/Methodology%20and%20Tools/Nmap)

---

*Complète cette page avec tes propres cas d’usage, astuces, ou résultats de scan lors de ta préparation OSCP !*