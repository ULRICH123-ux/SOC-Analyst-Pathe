# 🛠️ Toolbox Technique & Progression SOC

## 🛡️ Compétences Terminal & Investigation (Maîtrisées)

Voici les outils que j'utilise quotidiennement pour l'administration système et l'analyse de sécurité :

### 📂 Gestion & Audit Système
*   **`find`** : Localisation de fichiers par critères de sécurité (SUID, permissions 777, modifications récentes).
*   **`du` / `df`** : Analyse de l'occupation disque et détection de logs anormalement volumineux.
*   **`rsync`** : Transfert sécurisé et synchronisation de preuves numériques entre serveurs.
*   **`chmod` / `chown`** : Durcissement du système (Hardening) par la gestion des privilèges.

### 🕵️ Analyse de Logs & Data
*   **`grep`** : Extraction de motifs suspects (IOC) comme "Failed password" ou des payloads d'injection.
*   **`awk` / `cut`** : Parsing de logs structurés pour isoler des données précises (IPs, utilisateurs, timestamps).
*   **`sed`** : Nettoyage automatique de fichiers et transformation de texte pour l'investigation.

### ⚙️ Surveillance en Temps Réel
*   **`ps` / `top`** : Identification de processus malveillants et surveillance des ressources (CPU/RAM).

---

## 🚀 État d'avancement de la Roadmap (Status)

| Module | Sujet | Statut |
| :--- | :--- | :--- |
| **01** | **Fondamentaux Linux (Permissions, Processus, Audit)** | ✅ Terminé |
| **02** | **Réseau SOC (TCP Handshake, DNS Tunneling,http protocoles et filtres)** | ✅ Terminé |
| **03** | **Git & GitHub (Versionnage de projets, Portfolio)** | ✅ Terminé |
| **04** | **OWASP Top 10 - Injection SQL** | 🔄 **En cours** |
| **05** | **OWASP Top 10 - Broken Access Control** | ⏳ À venir |
| **06** | **Analyse de Malware & Investigation Numérique** | ⏳ À venir |
| **07** | **Mise en place d'un SIEM (Wazuh / ELK)** | ⏳ À venir |

---

> *Note : Chaque module validé fait l'objet d'un script ou d'une fiche de détection disponible dans ce dépôt.*