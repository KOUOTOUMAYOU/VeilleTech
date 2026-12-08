# Carte des sources — Veille Cybersécurité (Parc Web & Serveurs)

**Projet :** Vulnérabilités exploitées et avis de sécurité sur un parc Web & Serveurs  
**Destinataire :** RSSI et équipe d'administration systèmes & web  
**Périmètre suivi :** Apache, nginx, PHP, Drupal, WordPress, OpenSSH, Debian, Ubuntu, Linux  

---

## 1. Inventaire et justification des sources (13 sources)

| # | Source | Type | Format | URL / Point d'accès | Fiabilité | Pertinence | Quadrant | Justification |
|---|--------|------|--------|---------------------|-----------|------------|----------|---------------|
| 1 | **CISA KEV** | Primaire | JSON (API/Raw) | `https://raw.githubusercontent.com/cisagov/kev-data/main/known_exploited_vulnerabilities.json` | 5/5 | 5/5 | À automatiser en priorité | Catalogue officiel américain des failles dont l'exploitation est prouvée, avec date d'échéance. Indispensable pour prioriser les correctifs urgents. |
| 2 | **CERT-FR (Avis)** | Secondaire (officielle) | Flux RSS | `https://www.cert.ssi.gouv.fr/avis/feed/` | 5/5 | 5/5 | À automatiser en priorité | Avis de sécurité publiés par l'ANSSI en français, couvrant les serveurs Linux, services web et CMS. |
| 3 | **CERT-FR (Alertes)** | Secondaire (officielle) | Flux RSS | `https://www.cert.ssi.gouv.fr/alerte/feed/` | 5/5 | 5/5 | À automatiser en priorité | Alertes critiques et campagnes d'attaques actives nécessitant une réaction immédiate. |
| 4 | **GitHub Security Advisories** | Primaire | API REST JSON | `https://api.github.com/advisories` | 5/5 | 4/5 | À automatiser en priorité | Base officielle d'avis sur les bibliothèques et dépendances open source (écosystème PHP, web et outils serveur). |
| 5 | **NVD (NIST)** | Primaire | API REST 2.0 | `https://services.nvd.nist.gov/rest/json/cves/2.0` | 5/5 | 4/5 | À automatiser en priorité | Fiche de référence de chaque CVE avec score CVSS et description technique pour évaluer la sévérité. |
| 6 | **Debian Security Advisories (DSA)** | Primaire | Flux RSS | `https://www.debian.org/security/dsa` | 5/5 | 5/5 | À automatiser en priorité | Correctifs officiels pour Debian (couvre le noyau Linux, OpenSSH, Apache, nginx et PHP). |
| 7 | **Ubuntu Security Notices (USN)** | Primaire | Flux RSS | `https://ubuntu.com/security/notices/rss.xml` | 5/5 | 5/5 | À automatiser en priorité | Avis de sécurité officiels Canonical pour les serveurs Ubuntu (noyau, paquets web et SSH). |
| 8 | **Drupal Security Advisories** | Primaire | Flux RSS | `https://www.drupal.org/security/rss.xml` | 5/5 | 5/5 | À automatiser en priorité | Bulletins officiels de l'équipe sécurité Drupal (cœur et modules). |
| 9 | **WordPress.org Security** | Primaire | Flux RSS | `https://wordpress.org/news/category/security/feed/` | 5/5 | 5/5 | À automatiser en priorité | Annonces officielles des versions correctives de sécurité du cœur WordPress. |
| 10 | **PHP.net Releases** | Primaire | Flux RSS | `https://www.php.net/releases/feed.php` | 5/5 | 4/5 | À automatiser en priorité | Suivi direct des sorties et correctifs de sécurité PHP par l'équipe officielle. |
| 11 | **EPSS (FIRST)** | Primaire | API REST JSON | `https://api.first.org/data/v1/epss` | 5/5 | 4/5 | À surveiller / Enrichissement | Probabilité quotidienne qu'une CVE soit exploitée dans les 30 jours ; complète le score CVSS. |
| 12 | **Apache httpd & nginx Security Advisories** | Primaire | Pages web | `https://httpd.apache.org/security/vulnerabilities_24.html` / `https://nginx.org/en/security_advisories.html` | 5/5 | 4/5 | À surveiller de près | Pages officielles éditeurs consultées pour recouper et confirmer les failles sur les serveurs web (dans le respect des conditions d'accès). |
| 13 | **Wordfence Blog / Intelligence** | Secondaire | Flux RSS | `https://www.wordfence.com/feed/` | 4/5 | 4/5 | Signaux à recouper | Permet de repérer tôt les campagnes visant WordPress ; toujours recoupé avec NVD ou l'éditeur avant diffusion. |

---

## 2. Carte Fiabilité × Pertinence

```text
Fiabilité ↑
  5 │  Apache/nginx Advisories        │  CISA KEV · CERT-FR (Avis & Alertes)
    │  EPSS (FIRST)                   │  NVD · GitHub Advisories · Debian DSA
    │                                 │  Ubuntu USN · Drupal · WordPress · PHP
────┼─────────────────────────────────┼─────────────────────────────────────────
  3 │  Presse généraliste             │  Wordfence (signal à recouper)
    │  (À écarter)                    │  (Signaux à recouper)
    └─────────────────────────────────┴─────────────────────────────────────────→
                                                                   Pertinence →
```

---

## 3. Choix pour l'automatisation (Workflow n8n)

Le workflow quotidien (`n8n/collecte.json`) collecte en priorité trois sources complémentaires couvrant le parc sans redondance excessive :
1. **CISA KEV** (API JSON) — preuve d'exploitation réelle.
2. **CERT-FR Avis** (Flux RSS) — contexte français ANSSI et alertes majeures.
3. **GitHub Security Advisories** (API JSON) — dépendances et écosystème applicatif/web.

Les autres sources primaires (Debian DSA, Ubuntu USN, Drupal, WordPress, NVD, EPSS, Apache/nginx) servent à l'extension du flux ou au recoupement lors de la qualification humaine dans le registre Google Sheets.
