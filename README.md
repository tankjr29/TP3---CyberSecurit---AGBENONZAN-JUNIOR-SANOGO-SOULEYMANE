

````markdown
# 🔐 Projet Fil Rouge — Cybersécurité, Virtualisation & Cloud

## 📌 Présentation Générale

Ce projet s’inscrit dans le cadre du **Projet Fil Rouge – Licence 3 Cybersécurité**.  
Son objectif est de **concevoir, déployer, sécuriser et auditer** une plateforme Web critique hébergée dans un **environnement virtualisé**, puis exposée via un **cloud simulé**.

Le projet adopte une démarche méthodique inspirée des bonnes pratiques en cybersécurité et s’appuie sur le **NIST Cybersecurity Framework (CSF)**.

---

## ⚙️ Approche Adoptée

- Virtualisation d’une infrastructure Linux  
- Segmentation réseau (LAN / DMZ / Internet)  
- Simulation d’un environnement cloud à l’aide de Docker  
- Application des fonctions du **NIST Cybersecurity Framework**  

---

## 🎯 Objectifs du Projet

- Comprendre le rôle de la virtualisation en cybersécurité  
- Concevoir une architecture réseau segmentée et sécurisée  
- Réduire la surface d’attaque réseau et système  
- Identifier les vulnérabilités Web courantes  
- Analyser les journaux de sécurité et construire une timeline forensic  
- Proposer un plan de réponse à incident et des axes d’amélioration  

---

## 🧱 Architecture Globale

L’architecture mise en place repose sur une segmentation claire des zones réseau :

- **LAN interne** : services non exposés  
- **DMZ** : services accessibles depuis Internet (serveur Web, proxy)  
- **Internet** : accès externe simulé  
- **Pare-feu** : contrôle et filtrage des flux entre les zones  

📌 La virtualisation constitue le socle de l’infrastructure.  
📌 Le cloud est simulé via **Docker exécuté à l’intérieur de la machine virtuelle**.

---

## 🖥️ Environnement Technique

### 🔹 Virtualisation
- Hyperviseur : VirtualBox / VMware / KVM  
- Système invité : Ubuntu Server 22.04 LTS  

### 🔹 Cloud Simulé
- Docker & Docker Compose  
- Réseaux Docker segmentés :
  - `internal_lan`  
  - `lan_app`  
  - `web_dmz`  
  - `proxy_dmz`  
  - `public_net`  
  - `edge_transport_server_role`  

### 🔹 Services Déployés
- Serveur Web (DMZ)  
- Proxy (DMZ)  
- Services internes (LAN)  
- Accès SSH sécurisé  

---

## 🧭 Méthodologie — NIST Cybersecurity Framework

| Fonction NIST | Actions Réalisées |
|--------------|------------------|
| **Identify** | Identification des actifs, architecture, flux réseau, virtualisation |
| **Protect**  | Pare-feu, durcissement Linux, sécurisation Web |
| **Detect**   | Analyse des logs et corrélation d’événements |
| **Respond**  | Élaboration d’un plan de réponse à incident |
| **Recover**  | Recommandations et amélioration continue |

---

## 📂 Structure du Dépôt

```bash
.
├── virtualisation/
├── architecture-cloud/
├── network-security/
├── system-security/
├── web-security/
├── forensic/
├── nist-mapping/
└── report/
````

---

## 🔎 Outils Utilisés

* Docker / Docker Compose
* iptables / nftables
* Nmap
* Nikto
* curl
* SSH
* Journaux Linux

---

## 👥 Organisation du Travail (Binôme)

### 👤 AGBENONZAN KOSSIVI JACQUES JUNIOR — *Blue Team*

* Architecture & virtualisation
* Sécurité réseau et système
* Analyse des logs & forensic

### 👤 SANOGO SOULEYMANE — *Red Team*

* Analyse d’exposition réseau
* Tests d’attaque contrôlés
* Audit de sécurité Web

---

## 📄 Livrables Finaux

* Dépôt GitHub complet
* Rapport final (PDF / DOCX)
* Soutenance orale

---

## 🏁 Auteurs

* **AGBENONZAN KOSSIVI JACQUES JUNIOR**
* **SANOGO SOULEYMANE**

🎓 Licence 3 Cybersécurité
📅 Année académique : 2025–2026

```
