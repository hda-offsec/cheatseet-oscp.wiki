<h1>🦾 Gobuster – Cheatlist & Guide Complet</h1>
<p>Gobuster est un outil rapide et puissant écrit en Go, principalement utilisé pour la découverte de répertoires, de fichiers cachés et le fuzzing sur des serveurs web. Il supporte différents modes (directory/file brute force, DNS, VHost, S3, fuzzing générique…).</p>
<hr />
<h2>🚀 Installation</h2>
<pre><code class="language-bash">sudo apt install gobuster
# ou
go install github.com/OJ/gobuster/v3@latest
</code></pre>
<hr />
<h2>🧰 Modes d’utilisation</h2>
<h3>1. Discovery de répertoires/fichiers</h3>
<pre><code class="language-bash">gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt -t 20 -x php,html,txt -o resultat.txt
</code></pre>
<ul>
<li><p><strong>-u</strong> : URL cible</p>
</li>
<li><p><strong>-w</strong> : Wordlist (ex: <code>/usr/share/seclists/Discovery/Web-Content/common.txt</code>)</p>
</li>
<li><p><strong>-t</strong> : Threads (par défaut 10, augmenter pour plus de rapidité)</p>
</li>
<li><p><strong>-x</strong> : Extensions à tester (séparées par des virgules)</p>
</li>
<li><p><strong>-o</strong> : Fichier de sortie</p>
</li>
</ul>
<p><strong>Exemple minimal :</strong></p>
<pre><code class="language-bash">gobuster dir -u http://192.168.50.20 -w /usr/share/wordlists/dirb/common.txt
</code></pre>
<h3>2. Recherche de fichiers spécifiques</h3>
<pre><code class="language-bash">gobuster dir -u http://target -w /usr/share/seclists/Discovery/Web-Content/raft-small-files.txt
</code></pre>
<h3>3. Bruteforce DNS (subdomain enumeration)</h3>
<pre><code class="language-bash">gobuster dns -d example.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t 50 -o dns.txt
</code></pre>
<ul>
<li><p><strong>-d</strong> : Domaine cible</p>
</li>
<li><p><strong>-w</strong> : Wordlist de sous-domaines</p>
</li>
</ul>
<h3>4. Recherche de Virtual Hosts</h3>
<pre><code class="language-bash">gobuster vhost -u http://target -w /usr/share/seclists/Discovery/DNS/vhosts.txt
</code></pre>
<h3>5. Fuzzing générique (remplacer FUZZ dans l’URL)</h3>
<pre><code class="language-bash">gobuster fuzz -u "http://target/FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt
</code></pre>
<hr />
<h2>🏷️ Options principales</h2>

Option | Description
-- | --
-u | URL cible
-w | Wordlist à utiliser
-t | Nombre de threads (plus rapide mais plus bruyant)
-x | Extensions à tester (php,txt,html…)
-s | Codes HTTP à afficher (ex: -s 200,204,301,302,307,403,500)
-e | Suivre les redirections
-k | Ignore les erreurs SSL
-o | Fichier de sortie
–random-agent | User-Agent aléatoire
-b | Ignorer certains mots/tailles de réponse (ex: -b 404,403)


<hr />
<h2>📝 Exemples avancés</h2>
<ul>
<li><p><strong>Limiter aux codes HTTP 200 et 204 :</strong></p>
<pre><code class="language-bash">gobuster dir -u http://target -w wordlist.txt -s 200,204
</code></pre>
</li>
<li><p><strong>Ajouter des extensions :</strong></p>
<pre><code class="language-bash">gobuster dir -u http://target -w wordlist.txt -x php,txt,html
</code></pre>
</li>
<li><p><strong>Ignorer les erreurs SSL (utile sur HTTPS avec certifs auto-signés) :</strong></p>
<pre><code class="language-bash">gobuster dir -k -u https://target -w wordlist.txt
</code></pre>
</li>
<li><p><strong>Fuzz sur des endpoints d’API :</strong></p>
<pre><code class="language-bash">gobuster fuzz -u "https://target/api/FUZZ" -w endpoints.txt
</code></pre>
</li>
</ul>
<hr />
<h2>📂 Wordlists recommandées</h2>
<ul>
<li><p><code>/usr/share/wordlists/dirb/common.txt</code></p>
</li>
<li><p><code>/usr/share/seclists/Discovery/Web-Content/common.txt</code></p>
</li>
<li><p><code>/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt</code></p>
</li>
<li><p><code>/usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt</code></p>
</li>
<li><p><code>/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt</code></p>
</li>
</ul>
<hr />
<h2>🎯 Astuces & Bonnes pratiques</h2>
<ul>
<li><p>Toujours adapter la wordlist à la cible (petite pour un scan rapide, grosse pour du CTF).</p>
</li>
<li><p>Utiliser l’option <code>-x</code> pour augmenter le taux de découverte sur des serveurs web dynamiques.</p>
</li>
<li><p>Sur des serveurs lents, réduire le nombre de threads (<code>-t 5</code> par exemple).</p>
</li>
<li><p>Sur des environnements “bruyants”, privilégier des scans discrets (moins de threads, filtrer les codes HTTP).</p>
</li>
<li><p>Pour les environnements filtrés, tester l’option <code>-k</code> pour ignorer les erreurs SSL.</p>
</li>
</ul>
<hr />
<h2>🧩 Dépannage</h2>
<ul>
<li><p><strong>Problème de certificat SSL</strong> : Ajouter <code>-k</code></p>
</li>
<li><p><strong>Scan trop lent</strong> : Augmenter <code>-t</code> (attention à ne pas saturer le serveur)</p>
</li>
<li><p><strong>Trop de résultats inutiles</strong> : Filtrer avec <code>-s</code> ou ajuster la wordlist</p>
</li>
</ul>
<hr />
<h2>🔗 Ressources</h2>
<ul>
<li><p><a href="https://github.com/OJ/gobuster">Documentation officielle</a></p>
</li>
<li><p><a href="https://github.com/danielmiessler/SecLists">SecLists – Wordlists</a></p>
</li>
</ul>
<hr />
<p><em>Ajoute ici tes propres astuces, résultats de scan, ou cas particuliers rencontrés lors de tes pentests OSCP !</em></p>
# 🦾 Gobuster – Cheatlist & Guide Complet

Gobuster est un outil rapide et puissant écrit en Go, principalement utilisé pour la découverte de répertoires, de fichiers cachés et le fuzzing sur des serveurs web. Il supporte différents modes (directory/file brute force, DNS, VHost, S3, fuzzing générique…).

---

## 🚀 Installation

```bash
sudo apt install gobuster
# ou
go install github.com/OJ/gobuster/v3@latest
```

---

## 🧰 Modes d’utilisation

### 1. **Discovery de répertoires/fichiers**

```bash
gobuster dir -u http://target -w /usr/share/wordlists/dirb/common.txt -t 20 -x php,html,txt -o resultat.txt
```
- **-u** : URL cible
- **-w** : Wordlist (ex: `/usr/share/seclists/Discovery/Web-Content/common.txt`)
- **-t** : Threads (par défaut 10, augmenter pour plus de rapidité)
- **-x** : Extensions à tester (séparées par des virgules)
- **-o** : Fichier de sortie

**Exemple minimal :**
```bash
gobuster dir -u http://192.168.50.20 -w /usr/share/wordlists/dirb/common.txt
```

### 2. **Recherche de fichiers spécifiques**

```bash
gobuster dir -u http://target -w /usr/share/seclists/Discovery/Web-Content/raft-small-files.txt
```

### 3. **Bruteforce DNS (subdomain enumeration)**

```bash
gobuster dns -d example.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t 50 -o dns.txt
```
- **-d** : Domaine cible
- **-w** : Wordlist de sous-domaines

### 4. **Recherche de Virtual Hosts**

```bash
gobuster vhost -u http://target -w /usr/share/seclists/Discovery/DNS/vhosts.txt
```

### 5. **Fuzzing générique (remplacer FUZZ dans l’URL)**

```bash
gobuster fuzz -u "http://target/FUZZ" -w /usr/share/seclists/Discovery/Web-Content/common.txt
```

---

## 🏷️ Options principales

| Option        | Description                                                      |
|---------------|------------------------------------------------------------------|
| -u            | URL cible                                                        |
| -w            | Wordlist à utiliser                                              |
| -t            | Nombre de threads (plus rapide mais plus bruyant)                |
| -x            | Extensions à tester (php,txt,html...)                            |
| -s            | Codes HTTP à afficher (ex: `-s 200,204,301,302,307,403,500`)     |
| -e            | Suivre les redirections                                          |
| -k            | Ignore les erreurs SSL                                           |
| -o            | Fichier de sortie                                                |
| --random-agent| User-Agent aléatoire                                             |
| -b            | Ignorer certains mots/tailles de réponse (ex: `-b 404,403`)      |

---

## 📝 Exemples avancés

- **Limiter aux codes HTTP 200 et 204 :**
  ```bash
  gobuster dir -u http://target -w wordlist.txt -s 200,204
  ```

- **Ajouter des extensions :**
  ```bash
  gobuster dir -u http://target -w wordlist.txt -x php,txt,html
  ```

- **Ignorer les erreurs SSL (utile sur HTTPS avec certifs auto-signés) :**
  ```bash
  gobuster dir -k -u https://target -w wordlist.txt
  ```

- **Fuzz sur des endpoints d’API :**
  ```bash
  gobuster fuzz -u "https://target/api/FUZZ" -w endpoints.txt
  ```

---

## 📂 Wordlists recommandées

- `/usr/share/wordlists/dirb/common.txt`
- `/usr/share/seclists/Discovery/Web-Content/common.txt`
- `/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt`
- `/usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt`
- `/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt`

---

## 🎯 Astuces & Bonnes pratiques

- Toujours adapter la wordlist à la cible (petite pour un scan rapide, grosse pour du CTF).
- Utiliser l’option `-x` pour augmenter le taux de découverte sur des serveurs web dynamiques.
- Sur des serveurs lents, réduire le nombre de threads (`-t 5` par exemple).
- Sur des environnements “bruyants”, privilégier des scans discrets (moins de threads, filtrer les codes HTTP).
- Pour les environnements filtrés, tester l’option `-k` pour ignorer les erreurs SSL.

---

## 🧩 Dépannage

- **Problème de certificat SSL** : Ajouter `-k`
- **Scan trop lent** : Augmenter `-t` (attention à ne pas saturer le serveur)
- **Trop de résultats inutiles** : Filtrer avec `-s` ou ajuster la wordlist

---

## 🔗 Ressources

- [[Documentation officielle](https://github.com/OJ/gobuster)](https://github.com/OJ/gobuster)
- [[SecLists – Wordlists](https://github.com/danielmiessler/SecLists)](https://github.com/danielmiessler/SecLists)

---

*Ajoute ici tes propres astuces, résultats de scan, ou cas particuliers rencontrés lors de tes pentests OSCP !*