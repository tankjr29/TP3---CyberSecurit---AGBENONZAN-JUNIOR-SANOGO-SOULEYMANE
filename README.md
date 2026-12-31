# 🔐 Projet Fil Rouge — Cybersécurité, Virtualisation & Cloud

[![Niveau](https://img.shields.io/badge/Niveau-Licence%203%20Cybers%C3%A9curit%C3%A9-blue)](#) [![Framework](https://img.shields.io/badge/Framework-NIST%20CSF-0A58CA)](#) [![OS](https://img.shields.io/badge/OS-Ubuntu%20Server%2022.04%20LTS-E95420)](#) [![Cloud](https://img.shields.io/badge/Cloud%20Simul%C3%A9-Docker%20%26%20Compose-2496ED)](#) [![Année](https://img.shields.io/badge/Ann%C3%A9e-2025--2026-informational)](#)

> **Projet Fil Rouge (L3 Cybersécurité)** : conception, déploiement, durcissement, audit offensif contrôlé et analyse forensique d’une plateforme web critique hébergée sur une VM Ubuntu Server et segmentée via Docker, selon le **NIST Cybersecurity Framework (CSF)**.

---

## 📑 Table des matières

* [Présentation générale](#-pr%C3%A9sentation-g%C3%A9n%C3%A9rale)
* [Objectifs](#-objectifs)
* [Architecture globale](#-architecture-globale)
* [Environnement technique](#-environnement-technique)
* [Méthodologie — NIST CSF](#-m%C3%A9thodologie--nist-cybersecurity-framework)
* [Organisation du binôme (Purple Team)](#-organisation-du-bin%C3%B4me-purple-team)
* [Structure du dépôt](#-structure-du-d%C3%A9p%C3%B4t)
* [Démarrage rapide (environnement de lab)](#-d%C3%A9marrage-rapide-environnement-de-lab)
* [Outils utilisés](#-outils-utilis%C3%A9s)
* [Livrables et cadre éthique](#-livrables-et-cadre-%C3%A9thique)
* [Auteurs](#-auteurs)

---

## 📌 Présentation générale

Ce dépôt regroupe les travaux réalisés dans le cadre du **Projet Fil Rouge – Licence 3 Cybersécurité**. L’objectif est de reproduire le cycle de vie complet d’une infrastructure exposée :

1. **Socle virtualisé** : déploiement d’une machine virtuelle Linux isolée.
2. **Segmentation & cloud simulé** : orchestration de services conteneurisés sur plusieurs réseaux Docker cloisonnés.
3. **Défense & audit** : filtrage réseau, durcissement OS/SSH, tests d’intrusion contrôlés, corrélation de logs et timeline forensique.

---

## 🎯 Objectifs

* Comprendre l’apport de la virtualisation et de l’isolation réseau en défense en profondeur.
* Concevoir une segmentation **Internet / DMZ / LAN** limitant les mouvements latéraux.
* Réduire la surface d’attaque système, réseau et applicative.
* Identifier et corriger des vulnérabilités web courantes (en-têtes, exposition, configuration).
* Reconstituer une chronologie d’attaque (forensic) à partir des journaux.
* Formaliser un plan de réponse à incident (IRP) et une cartographie **NIST CSF**.

---

## 🧱 Architecture globale

```text
                        [ Internet (simulé) ]
                                  │
                         (Flux HTTP/HTTPS)
                                  ▼
                    ┌───────────────────────────┐
                    │   Pare-feu (iptables /    │
                    │        nftables)          │
                    └─────────────┬─────────────┘
                                  │
        ┌─────────────────────────┴─────────────────────────┐
        ▼                                                   ▼
┌───────────────────┐                               ┌───────────────────┐
│     DMZ (Edge)    │                               │   Admin / SSH     │
│  - Reverse Proxy  │                               │  (Accès restreint)│
│  - Serveur Web    │                               └───────────────────┘
└─────────┬─────────┘
          │ (Flux applicatifs contrôlés)
          ▼
┌───────────────────┐
│    LAN Interne    │
│  - Services app   │
│  - Données / DB   │
│  (Non exposés)    │
└───────────────────┘
```

* **VM hôte invitée** : socle d’exécution (Ubuntu Server 22.04 LTS).
* **Réseaux Docker** : cloisonnement logique des flux (`public_net`, `edge_transport`, `proxy_dmz`, `web_dmz`, `app_lan`, `internal_lan` — *à documenter précisément dans `architecture-cloud/` avec la matrice de flux*).

---

## 🖥️ Environnement technique

| Couche | Technologies / Composants |
| :--- | :--- |
| **Virtualisation** | VirtualBox / VMware / KVM |
| **Système invité** | Ubuntu Server 22.04 LTS |
| **Conteneurisation** | Docker & Docker Compose |
| **Réseaux Docker** | `public_net`, `edge_transport`, `proxy_dmz`, `web_dmz`, `app_lan`, `internal_lan` |
| **Services** | Reverse proxy (DMZ), serveur web (DMZ), services internes (LAN), OpenSSH durci |

---

## 🧭 Méthodologie — NIST Cybersecurity Framework

| Fonction NIST | Actions menées | Preuves / Dossiers associés |
| :--- | :--- | :--- |
| **Identify** | Inventaire des actifs, cartographie zones/flux, analyse de surface | `nist-mapping/`, `architecture-cloud/` |
| **Protect** | Règles `iptables`/`nftables`, durcissement Linux/SSH, sécurisation web | `network-security/`, `system-security/`, `web-security/` |
| **Detect** | Collecte, analyse et corrélation des journaux (`journalctl`, logs web/proxy) | `forensic/` |
| **Respond** | Procédures de confinement, escalade et plan de réponse à incident | `report/` |
| **Recover** | Retours d’expérience (REX), correctifs, recommandations continues | `report/`, `nist-mapping/` |

---

## 👥 Organisation du binôme (Purple Team)

| Rôle | Membre | Périmètre principal |
| :--- | :--- | :--- |
| **Blue Team** | **AGBENONZAN KOSSIVI JACQUES JUNIOR** | Virtualisation, architecture cloud, pare-feu, durcissement système, logs & forensic |
| **Red Team** | **SANOGO SOULEYMANE** | Cartographie d’exposition, scans/tests d’intrusion contrôlés, audit sécurité web |

> La coordination entre les deux volets permet de valider l’efficacité réelle des contrôles (détection et blocage des scénarios testés).

---

## 📂 Structure du dépôt

```text
.
├── virtualisation/          # Scripts et paramètres de déploiement de la VM
├── architecture-cloud/      # Compose files, segmentation Docker et matrice de flux
├── network-security/        # Règles iptables/nftables et scripts de filtrage
├── system-security/         # Durcissement OS, politiques SSH et contrôle d'accès
├── web-security/            # Audits, configurations proxy/web et correctifs
├── forensic/                # Collecte, preuves, corrélation et timeline d'incident
├── nist-mapping/            # Traçabilité des mesures vers le NIST CSF
└── report/                  # Rapport final (PDF/DOCX), annexes et support de soutenance
```

---

## 🚀 Démarrage rapide (environnement de lab)

> Les commandes exactes dépendent des scripts présents dans chaque dossier.

```bash
# 1. Cloner le dépôt
git clone <URL_DU_DEPOT>
cd <NOM_DU_DEPOT>

# 2. Vérifier la configuration réseau et les variables d'environnement
ls -la virtualisation/ architecture-cloud/ network-security/

# 3. Déployer la stack simulée (exemple)
cd architecture-cloud && docker compose config
```

---

## 🔎 Outils utilisés

* **Infrastructure & Réseau** : Docker, Docker Compose, `iptables` / `nftables`, OpenSSH
* **Audit & Offensif contrôlé** : Nmap, Nikto, cURL
* **Observabilité & Forensic** : `journalctl`, Logwatch, journaux applicatifs/proxy

---

## 📄 Livrables et cadre éthique

### Livrables finaux

* Dépôt GitHub complet, reproductible et documenté
* Rapport final (PDF / DOCX) incluant la timeline forensique et le mapping NIST
* Support et soutenance orale

### Cadre légal et éthique

Tous les tests d’intrusion, scans de ports et audits web ont été exécutés **exclusivement dans l’environnement virtualisé dédié au projet**, avec autorisation académique explicite.

---

## 🏁 Auteurs

* **AGBENONZAN KOSSIVI JACQUES JUNIOR**
* **SANOGO SOULEYMANE**

🎓 **Licence 3 Cybersécurité** — 📅 Année académique **2025–2026**
