# Veille Technologique B3 — Cybersécurité (Parc Web & Serveurs)

Chaîne de veille automatisée et contrôlée par l'humain sur les **vulnérabilités exploitées et avis de sécurité** touchant un parc Web & Serveurs (`Apache`, `nginx`, `PHP`, `Drupal`, `WordPress`, `OpenSSH`, `Debian`, `Ubuntu`, `Linux`).

- **Spécialité :** Cybersécurité (Bachelor 3 — KEYCE)
- **Destinataire :** RSSI et équipe d'administration systèmes & web
- **Binôme :** Ayano (Pôle Data & Automatisation n8n) & Bako (Pôle IA Hermes, Obsidian & Notion)

---

## 1. Architecture de la chaîne de veille

```text
Sources (CISA KEV, CERT-FR, GitHub Advisories)
   │  chaque jour à 8h00
   ▼
n8n (collecte.json) : normalisation (6 champs), filtre < 7j, dédoublonnage, classement IA
   ├── si urgent ──► Alerte immédiate Telegram
   ▼
Google Sheets (Registre) ◄── CONTRÔLE HUMAIN 1 : score /10, décision (retenu / écarté), commentaire
   │  chaque jour avant 13h00 (ex. 12h00)
   ▼
n8n (export_hebdo.json) ──► veille/semaine-AAAA-MM-JJ.json
   │  chaque jour à 13h00
   ▼
Hermes Agent (cron + brief-veille)
   ├──► coffre/*.md (fiches Obsidian mises à jour)
   └──► brouillons/brief-AAAA-MM-JJ.md
   │  CONTRÔLE HUMAIN 2 : relecture, correction (2 commits Git distincts)
   ▼
valides/brief-AAAA-MM-JJ.md
   │  détection automatique (Local File Trigger)
   ▼
n8n (publication.json) ──► Base Notion « Briefs » + notification Telegram
   │  mise à jour manuelle après chaque brief
   ▼
Page Notion « Radar » (Corriger / Surveiller / Informer / Écarter)
```

---

## 2. Structure du dépôt

```text
VeilleTech/
├── README.md                              # Documentation et guide de configuration
├── fiche-besoin.yaml                      # Périmètre, produits, mots-clés, exclusions
├── sources.md                             # Carte des 13 sources et justification
├── n8n/
│   ├── collecte.json                      # Workflow 1 : collecte quotidienne + IA + Sheets + Telegram
│   ├── export_hebdo.json                  # Workflow 2 : export hebdomadaire des éléments retenus
│   └── publication.json                   # Workflow 3 : détection valides/ -> Notion + Telegram
├── hermes/skills/brief-veille/SKILL.md    # Compétence Hermes (lecture/écriture fichiers uniquement)
├── coffre/                                # Coffre Obsidian (fiches reliées par [[...]])
├── veille/                                # Exports hebdomadaires JSON générés par n8n
├── brouillons/                            # Brouillons générés par Hermes (avant relecture)
├── valides/                               # Briefs relus, corrigés et validés par l'humain
├── bilan.md                               # Bilan critique de fin de projet
├── .env.example                           # Modèle des variables d'environnement (sans secrets)
└── .gitignore                             # Exclusion .env, clés JSON et .obsidian/workspace*
```

---

## 3. Configuration des connexions et installation

> **Sécurité :** Aucun secret (clé API, jeton Notion/Telegram, compte de service Google) n'est stocké dans le dépôt. Les identifiants sont placés dans les *Credentials* de n8n ou dans le fichier `.env` local de Hermes.

### A. Préparer n8n avec Docker (montage du dépôt)
Lancer n8n en montant le dossier du dépôt sur `/home/node/veille` pour partager `veille/` et `valides/` :

```bash
docker volume create n8n_data
docker run -d --name n8n -p 5678:5678 \
  -e GENERIC_TIMEZONE=Europe/Paris -e TZ=Europe/Paris \
  -e N8N_RESTRICT_FILE_ACCESS_TO=/home/node/veille \
  -v n8n_data:/home/node/.n8n \
  -v "$(pwd)":/home/node/veille \
  docker.n8n.io/n8nio/n8n:stable
```

Importer ensuite les trois workflows depuis `n8n/` (`collecte.json`, `export_hebdo.json`, `publication.json`).

### B. Google Sheets (Registre)
1. Créer un projet dans **Google Cloud Console** et activer l'**API Google Sheets**.
2. Créer un **compte de service**, télécharger sa clé JSON (stockée hors du dépôt Git) et coller ses identifiants dans un credential **Google Service Account** dans n8n.
3. Créer une feuille Google Sheets avec les 8 colonnes exactes :  
   `date` | `source` | `titre` | `lien` | `categorie_ia` | `score` | `decision` | `commentaire`
4. Partager la feuille en édition avec l'adresse e-mail du compte de service.

### C. Notion (Vitrine destinataire)
1. Créer un espace Notion contenant :
   - La base de données **`Briefs`** (`titre`, `semaine`, `nombre d'urgents`, `lien GitHub`)
   - La page **`Radar`** (4 anneaux Cybersécurité : `Corriger`, `Surveiller`, `Informer`, `Écarter`)
   - La page **`À propos`** (sujet, destinataire, périmètre, sources, fréquence)
2. Créer une intégration interne sur `notion.so/profile/integrations` pour obtenir le `NOTION_TOKEN`.
3. Sur la page parente et sur la base `Briefs`, ouvrir **`⋯` → `Connexions`** et ajouter l'intégration créée.

### D. Telegram (Alertes et notifications)
1. Créer le bot avec **`@BotFather`** (`/newbot`) pour obtenir le `TELEGRAM_BOT_TOKEN`.
2. Démarrer une conversation avec le bot puis récupérer le `TELEGRAM_CHAT_ID` via `https://api.telegram.org/bot<TOKEN>/getUpdates`.
3. Renseigner ce jeton dans n8n (credential Telegram) et dans Hermes (`Channels → Telegram → Manual Setup`).

### E. Modèles de langage (OpenRouter / Gemini) & Hermes Agent
1. **n8n :** configurer la clé API du modèle (Gemini / OpenRouter) dans les *Credentials* de n8n pour le nœud `Text Classifier`.
2. **Hermes Agent :**
   - Choisir un modèle gratuit via `hermes model` (ex. `nvidia/nemotron-3-ultra-550b-a55b:free` sur OpenRouter).
   - Copier `hermes/skills/brief-veille/SKILL.md` dans le dossier `skills/brief-veille/` de Hermes.
   - Planifier la tâche quotidienne (exécutée chaque jour à 13h00, après l'export n8n et la qualification) depuis `D:\VeilleTech` :
     ```powershell
     hermes cron create "0 13 * * *" "Place-toi dans D:\VeilleTech et redige le brief de veille de la semaine avec la competence brief-veille" --skill brief-veille --name "Brief veille quotidien" --deliver telegram --workdir "D:\VeilleTech" --timezone "Europe/Paris"
     ```

---

## 4. Mode d'emploi quotidien du binôme

1. **Matin (8h00 – 12h00) :** `collecte.json` collecte à 8h00 puis vous qualifiez le registre Google Sheets (note `/10`, `retenu` ou `écarté`, `commentaire`).
2. **Avant 13h00 (ex. 12h00, n8n) :** `export_hebdo.json` exporte les éléments `retenu` dans `veille/semaine-AAAA-MM-JJ.json` et Ayano pousse le fichier sur GitHub.
3. **13h00 (Hermes) :** la tâche cron lit `veille/semaine-AAAA-MM-JJ.json`, met à jour les fiches dans `coffre/` et génère `brouillons/brief-AAAA-MM-JJ.md`.
4. **Relecture humaine (2 commits distincts obligatoires) :**
   - **Commit 1 :** ajouter le brouillon brut généré par Hermes dans `brouillons/` et les fiches `coffre/` (`feat(brief): brouillon brut genere par Hermes AAAA-MM-JJ`).
   - **Relecture :** vérifier chaque lien, identifiant CVE, date et cohérence avec `fiche-besoin.yaml`, corriger si nécessaire et signer `relu par : <Nom>`.
   - **Commit 2 :** déplacer le fichier avec `git mv brouillons/brief-AAAA-MM-JJ.md valides/brief-AAAA-MM-JJ.md` et commiter (`docs(brief): relecture, corrections et validation AAAA-MM-JJ`).
5. **Diffusion :** `publication.json` détecte le fichier dans `valides/`, crée la page dans Notion `Briefs` et notifie sur Telegram. Bako met ensuite à jour la page Notion `Radar`.
