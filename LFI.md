## 📌 Tableau des Fonctions d'Inclusion de Fichiers

| **Langage** | **Fonction** | **Lit le fichier** | **Exécute le fichier** | **Accepte une URL distante** | **Niveau de risque** |
|------------|-------------|-----------------|-----------------|-----------------|-----------------|
| **PHP** | `include()` / `include_once()` | ✅ Oui | ✅ Oui | ✅ Oui | 🔴 **Très dangereux** |
|  | `require()` / `require_once()` | ✅ Oui | ✅ Oui | ❌ Non | 🟠 **Dangereux** |
|  | `file_get_contents()` | ✅ Oui | ❌ Non | ✅ Oui | 🟡 **Peut être risqué** |
|  | `fopen()` / `file()` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
| **NodeJS** | `fs.readFile()` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
|  | `fs.sendFile()` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
|  | `res.render()` | ✅ Oui | ✅ Oui | ❌ Non | 🟠 **Dangereux** |
| **Java** | `include` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
|  | `import` | ✅ Oui | ✅ Oui | ✅ Oui | 🔴 **Très dangereux** |
| **.NET** | `@Html.Partial()` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
|  | `@Html.RemotePartial()` | ✅ Oui | ❌ Non | ✅ Oui | 🟡 **Peut être risqué** |
|  | `Response.WriteFile()` | ✅ Oui | ❌ Non | ❌ Non | 🟢 **Sûr (lecture uniquement)** |
|  | `include` | ✅ Oui | ✅ Oui | ✅ Oui | 🔴 **Très dangereux** |

---

### 🎯 Comment l'utiliser pour un assessment ?
- 🔴 **Très dangereux** → **Tester absolument** ! Peut permettre de **lire des fichiers sensibles ou exécuter du code malveillant**.
- 🟠 **Dangereux** → À tester, peut être exploitable si mal configuré.
- 🟡 **Peut être risqué** → **Regarder si l'entrée utilisateur est filtrée**. Peut être exploité pour lire des fichiers distants.
- 🟢 **Sûr (lecture uniquement)** → Peu de risques directs, mais peut aider pour de l’énumération.

---