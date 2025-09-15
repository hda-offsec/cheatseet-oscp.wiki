<h1>🕸️ WPScan – Cheatlist & Guide Complet</h1>
<p>WPScan est l’outil incontournable pour l’audit de sites WordPress. Il permet d’identifier les vulnérabilités, de lister les plugins, thèmes, utilisateurs, et de détecter les faiblesses de configuration.<br />
Cette page propose une synthèse pédagogique, des commandes clés, des options avancées et des astuces pour maximiser tes scans OSCP.</p>
<hr />
<h2>🚀 Commande de base</h2>
<pre><code class="language-bash">wpscan --url https://TARGET
</code></pre>
<ul>
<li><p>Scanne le site cible et affiche les vulnérabilités connues.</p>
</li>
</ul>
<hr />
<h2>🔍 Commandes avancées & options utiles</h2>

Option / Action | Commande / Description
-- | --
Désactiver la vérification TLS | --disable-tls-checks
User-Agent aléatoire | --random-user-agent
Enumérer les plugins | --enumerate p
Enumérer les thèmes | --enumerate t
Enumérer les utilisateurs | --enumerate u
Enumérer les vulnérabilités de thèmes/plugins | --enumerate vt
Mode de détection agressif | --detection-mode aggressive
Détection agressive plugins/thèmes | --plugins-detection aggressive --themes-detection aggressive
Détection version plugins/thèmes | --plugins-version-detection aggressive
Utiliser une API pour vulnérabilités | --api-token TOKEN
Forcer le scan même si erreurs | --force
Changer le répertoire wp-content | --wp-content-dir newcontentdir
Changer le répertoire plugins | --wp-plugins-dir newcontentdir/apps
Exporter les résultats | --output wpscan_results.txt
Limiter le scan aux vulnérabilités connues | --enumerate vp
Brute-force des mots de passe | --passwords /path/to/wordlist.txt --usernames admin


<p><strong>Exemple complet :</strong></p>
<pre><code class="language-bash">wpscan --url https://TARGET \
  --disable-tls-checks \
  --random-user-agent \
  --enumerate vt,u \
  --detection-mode aggressive \
  --api-token TOKEN \
  --output wpscan_results.txt
</code></pre>
<hr />
<h2>🎯 Tips & Bonnes pratiques</h2>
<ul>
<li><p><strong>API WPVulnDB</strong> : Inscris-toi sur <a href="https://wpvulndb.com/">wpvulndb.com</a> pour obtenir un token et enrichir tes résultats.</p>
</li>
<li><p><strong>Changer le répertoire wp-content</strong> : Utile si la cible a personnalisé les chemins (<code>--wp-content-dir</code>, <code>--wp-plugins-dir</code>).</p>
</li>
<li><p><strong>User-Agent aléatoire</strong> : Pour éviter les blocages par certains WAF.</p>
</li>
<li><p><strong>Brute-force utilisateurs</strong> : Utilise une wordlist ciblée et limite le nombre de tentatives pour éviter le bannissement.</p>
</li>
<li><p><strong>Détection agressive</strong> : À utiliser sur des environnements de test ou CTF, pas sur des sites en production.</p>
</li>
<li><p><strong>Export des résultats</strong> : Toujours sauvegarder pour analyse post-scan.</p>
</li>
<li><p><strong>Enumération avancée</strong> : Combine l’énumération des utilisateurs, plugins et thèmes pour maximiser la surface d’attaque.</p>
</li>
<li><p><strong>Scan programmé</strong> : Utilise WPScan dans tes scripts d’automatisation pour surveiller régulièrement tes sites.</p>
</li>
</ul>
<hr />
<h2>📚 Exemples de scans OSCP</h2>
<ul>
<li><p><strong>Scan complet avec toutes les options d’énumération</strong></p>
<pre><code class="language-bash">wpscan --url https://TARGET --enumerate ap,at,au,vt,tt,cb
</code></pre>
<ul>
<li><p><code>ap</code> : Plugins activés</p>
</li>
<li><p><code>at</code> : Thèmes activés</p>
</li>
<li><p><code>au</code> : Utilisateurs</p>
</li>
<li><p><code>vt</code> : Vulnérabilités plugins/thèmes</p>
</li>
<li><p><code>tt</code> : Thèmes installés</p>
</li>
<li><p><code>cb</code> : Config backup files</p>
</li>
</ul>
</li>
<li><p><strong>Brute-force utilisateur admin</strong></p>
<pre><code class="language-bash">wpscan --url https://TARGET --passwords /usr/share/wordlists/rockyou.txt --usernames admin
</code></pre>
</li>
<li><p><strong>Scan d’un WordPress custom (chemins modifiés)</strong></p>
<pre><code class="language-bash">wpscan --url https://TARGET --wp-content-dir customdir --wp-plugins-dir customdir/plugins
</code></pre>
</li>
</ul>
<hr />
<h2>🛠️ Outils complémentaires</h2>
<ul>
<li><p><strong>WhatWeb / Wappalyzer</strong> : Pour identifier les technologies web avant WPScan.</p>
</li>
<li><p><strong>Gobuster / Dirsearch</strong> : Pour brute-force des répertoires et fichiers cachés (<code>wp-config.php</code>, backups…).</p>
</li>
<li><p><strong>Burp Suite</strong> : Pour tester les formulaires de login et automatiser le brute-force.</p>
</li>
</ul>
<hr />
<h2>🐾 Astuces OSCP</h2>
<ul>
<li><p>Vérifie la version WordPress (<code>--detection-mode aggressive</code>) pour cibler les exploits.</p>
</li>
<li><p>Enumère les utilisateurs pour préparer un brute-force ciblé.</p>
</li>
<li><p>Cherche les plugins/thèmes non mis à jour, souvent vulnérables.</p>
</li>
<li><p>Utilise le mode verbeux (<code>-v</code>) pour plus d’informations.</p>
</li>
<li><p>Pense à tester les fichiers de backup (<code>wp-config.php.bak</code>, <code>.zip</code>, <code>.tar</code>).</p>
</li>
</ul>
<hr />
<h2>🔗 Ressources</h2>
<ul>
<li><p><a href="https://github.com/wpscanteam/wpscan">WPScan Documentation</a></p>
</li>
<li><p><a href="https://wpvulndb.com/">WPVulnDB</a></p>
</li>
<li><p><a href="https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/CMS/WordPress">PayloadAllTheThings – WordPress</a></p>
</li>
</ul>
<hr />
<p><em>Ajoute ici tes propres astuces, cas d’usage ou résultats de scan pour rendre la toolbox WordPress encore plus efficace !</em></p>
# 🕸️ WPScan – Cheatlist & Guide Complet

WPScan est l’outil incontournable pour l’audit de sites WordPress. Il permet d’identifier les vulnérabilités, de lister les plugins, thèmes, utilisateurs, et de détecter les faiblesses de configuration.  
Cette page propose une synthèse pédagogique, des commandes clés, des options avancées et des astuces pour maximiser tes scans OSCP.

---

## 🚀 Commande de base

```bash
wpscan --url https://TARGET
```
- Scanne le site cible et affiche les vulnérabilités connues.

---

## 🔍 Commandes avancées & options utiles

| Option / Action                                | Commande / Description                                                                 |
|------------------------------------------------|----------------------------------------------------------------------------------------|
| Désactiver la vérification TLS                 | `--disable-tls-checks`                                                                |
| User-Agent aléatoire                          | `--random-user-agent`                                                                 |
| Enumérer les plugins                          | `--enumerate p`                                                                       |
| Enumérer les thèmes                           | `--enumerate t`                                                                       |
| Enumérer les utilisateurs                     | `--enumerate u`                                                                       |
| Enumérer les vulnérabilités de thèmes/plugins  | `--enumerate vt`                                                                      |
| Mode de détection agressif                    | `--detection-mode aggressive`                                                         |
| Détection agressive plugins/thèmes             | `--plugins-detection aggressive --themes-detection aggressive`                        |
| Détection version plugins/thèmes               | `--plugins-version-detection aggressive`                                              |
| Utiliser une API pour vulnérabilités           | `--api-token TOKEN`                                                                   |
| Forcer le scan même si erreurs                 | `--force`                                                                             |
| Changer le répertoire wp-content               | `--wp-content-dir newcontentdir`                                                      |
| Changer le répertoire plugins                  | `--wp-plugins-dir newcontentdir/apps`                                                 |
| Exporter les résultats                        | `--output wpscan_results.txt`                                                         |
| Limiter le scan aux vulnérabilités connues     | `--enumerate vp`                                                                      |
| Brute-force des mots de passe                  | `--passwords /path/to/wordlist.txt --usernames admin`                                 |

**Exemple complet :**
```bash
wpscan --url https://TARGET \
  --disable-tls-checks \
  --random-user-agent \
  --enumerate vt,u \
  --detection-mode aggressive \
  --api-token TOKEN \
  --output wpscan_results.txt
```

---

## 🎯 Tips & Bonnes pratiques

- **API WPVulnDB** : Inscris-toi sur [[wpvulndb.com](https://wpvulndb.com/)](https://wpvulndb.com/) pour obtenir un token et enrichir tes résultats.
- **Changer le répertoire wp-content** : Utile si la cible a personnalisé les chemins (`--wp-content-dir`, `--wp-plugins-dir`).
- **User-Agent aléatoire** : Pour éviter les blocages par certains WAF.
- **Brute-force utilisateurs** : Utilise une wordlist ciblée et limite le nombre de tentatives pour éviter le bannissement.
- **Détection agressive** : À utiliser sur des environnements de test ou CTF, pas sur des sites en production.
- **Export des résultats** : Toujours sauvegarder pour analyse post-scan.
- **Enumération avancée** : Combine l’énumération des utilisateurs, plugins et thèmes pour maximiser la surface d’attaque.
- **Scan programmé** : Utilise WPScan dans tes scripts d’automatisation pour surveiller régulièrement tes sites.

---

## 📚 Exemples de scans OSCP

- **Scan complet avec toutes les options d’énumération**
  ```bash
  wpscan --url https://TARGET --enumerate ap,at,au,vt,tt,cb
  ```
  - `ap` : Plugins activés
  - `at` : Thèmes activés
  - `au` : Utilisateurs
  - `vt` : Vulnérabilités plugins/thèmes
  - `tt` : Thèmes installés
  - `cb` : Config backup files

- **Brute-force utilisateur admin**
  ```bash
  wpscan --url https://TARGET --passwords /usr/share/wordlists/rockyou.txt --usernames admin
  ```

- **Scan d’un WordPress custom (chemins modifiés)**
  ```bash
  wpscan --url https://TARGET --wp-content-dir customdir --wp-plugins-dir customdir/plugins
  ```

---

## 🛠️ Outils complémentaires

- **WhatWeb / Wappalyzer** : Pour identifier les technologies web avant WPScan.
- **Gobuster / Dirsearch** : Pour brute-force des répertoires et fichiers cachés (`wp-config.php`, backups…).
- **Burp Suite** : Pour tester les formulaires de login et automatiser le brute-force.

---

## 🐾 Astuces OSCP

- Vérifie la version WordPress (`--detection-mode aggressive`) pour cibler les exploits.
- Enumère les utilisateurs pour préparer un brute-force ciblé.
- Cherche les plugins/thèmes non mis à jour, souvent vulnérables.
- Utilise le mode verbeux (`-v`) pour plus d’informations.
- Pense à tester les fichiers de backup (`wp-config.php.bak`, `.zip`, `.tar`).

---

## 🔗 Ressources

- [[WPScan Documentation](https://github.com/wpscanteam/wpscan)](https://github.com/wpscanteam/wpscan)
- [[WPVulnDB](https://wpvulndb.com/)](https://wpvulndb.com/)
- [[PayloadAllTheThings – WordPress](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/CMS/WordPress)](https://github.com/swisskyrepo/PayloadsAllTheThings/tree/master/CMS/WordPress)

---

*Ajoute ici tes propres astuces, cas d’usage ou résultats de scan pour rendre la toolbox WordPress encore plus efficace !*