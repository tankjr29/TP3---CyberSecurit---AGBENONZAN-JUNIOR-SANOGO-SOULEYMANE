```markdown
# 🔐 Projet Fil Rouge — Cybersécurité, Virtualisation & Cloud

## 📌 Présentation générale

Ce projet s’inscrit dans le cadre du **Projet Fil Rouge – Licence 3 Cybersécurité**.  
Il a pour objectif de **concevoir, déployer, sécuriser et auditer** une plateforme web critique hébergée dans un **environnement virtualisé**, puis exposée via un **cloud simulé**.

L’ensemble du projet repose sur une approche méthodique inspirée des bonnes pratiques de la cybersécurité et s’appuie sur le **NIST Cybersecurity Framework (CSF)**.

---

## ⚙️ Approche adoptée

- **Virtualisation** d’une infrastructure Linux  
- **Segmentation réseau** (LAN / DMZ / Internet)  
- **Cloud simulé** à l’aide de Docker  
- Mise en œuvre des fonctions du **NIST Cybersecurity Framework**

---

## 🎯 Objectifs du projet

- Comprendre le rôle de la virtualisation en cybersécurité  
- Concevoir une architecture réseau segmentée et sécurisée  
- Réduire la surface d’attaque réseau et système  
- Identifier des vulnérabilités web courantes  
- Analyser les journaux de sécurité et construire une timeline forensique  
- Proposer une réponse à incident et des axes d’amélioration  

---

## 🧱 Architecture globale

L’architecture mise en place repose sur une segmentation claire des zones réseau :

- **LAN interne** : services non exposés  
- **DMZ** : services accessibles depuis Internet (serveur web, proxy)  
- **Internet** : accès externe simulé  
- **Pare-feu** : contrôle et filtrage des flux entre les zones  

📌 La virtualisation constitue le socle de l’infrastructure.  
📌 Le cloud est simulé via **Docker à l’intérieur de la machine virtuelle**.

---

## 🖥️ Environnement technique

### Virtualisation
- Hyperviseur : VirtualBox / VMware / KVM  
- Système invité : Ubuntu Server 22.04 LTS  

### Cloud simulé
- Docker & Docker Compose  
- Réseaux Docker segmentés :
  - `internal_lan`  
  - `web_dmz`  
  - `public_net`
  - `app_lan`  
  - `edge_transport`  
  - `proxy_dmz`  

### Services déployés
- Serveur web (DMZ)  
- Proxy (DMZ)  
- Services internes (LAN)  
- Accès SSH sécurisé  

---

## 🧭 Méthodologie — NIST Cybersecurity Framework

| Fonction NIST | Actions réalisées |
|--------------|------------------|
| **Identify** | Cartographie des actifs, architecture réseau, flux |
| **Protect**  | Pare-feu, durcissement Linux, sécurité web |
| **Detect**   | Analyse des logs et corrélation d'événements |
| **Respond**  | Plan de réponse à incident |
| **Recover**  | Recommandations et amélioration continue |

---

## 📂 Structure du dépôt

```bash
.
├── virtualisation/          # Scripts de déploiement VM
├── architecture-cloud/      # Configuration Docker et réseaux
├── network-security/        # Règles iptables/nftables
├── system-security/         # Durcissement système
├── web-security/           # Analyse et sécurisation web
├── forensic/               # Analyse des logs et timeline
├── nist-mapping/           # Correspondance NIST CSF
└── report/                 # Livrables et documentation
```

---

## 🔎 Outils utilisés

- Docker / Docker Compose  
- iptables / nftables  
- Nmap  
- Nikto  
- cURL  
- OpenSSH  
- Journalctl / Logwatch  

---

## 👥 Organisation du travail (binôme)

### 👤 AGBENONZAN KOSSIVI JACQUES JUNIOR — *Blue Team*
- Architecture et virtualisation  
- Sécurité réseau et système  
- Analyse des logs et forensic  

### 👤 SANOGO SOULEYMANE — *Red Team*
- Analyse d’exposition réseau  
- Tests d’intrusion contrôlés  
- Audit de sécurité web  

---

## 📄 Livrables finaux

- Dépôt GitHub complet  
- Rapport final (PDF/DOCX)  
- Soutenance orale  

---

## 🏁 Auteurs

**AGBENONZAN KOSSIVI JACQUES JUNIOR**  
**SANOGO SOULEYMANE**  

🎓 Licence 3 Cybersécurité  
📅 Année académique : 2025–2026
```
