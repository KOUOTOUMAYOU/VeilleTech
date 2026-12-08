---
name: brief-veille
description: "Rédiger le brief hebdomadaire Cybersécurité depuis veille/ et mettre à jour le coffre Obsidian."
---

# Compétence Brief de veille Cybersécurité

## Outils et sécurité
- N'utilise QUE la lecture et l'écriture de fichiers.
- Ne lis ni ne transmets jamais le contenu des sections `## Notes personnelles` d'Obsidian.

## Étapes à suivre
1. Lis `fiche-besoin.yaml` pour connaître le parc (`Apache`, `nginx`, `PHP`, `Drupal`, `WordPress`, `OpenSSH`, `Debian`, `Ubuntu`, `Linux`), les mots-clés et les exclusions.
2. Lis le fichier le plus récent dans `veille/semaine-*.json`.
3. Classe chaque élément par rapport à `fiche-besoin.yaml` :
   - **Urgent** : vulnérabilité exploitée ou critique touchant un produit du parc.
   - **À lire** : élément pertinent pour le parc ne demandant pas de correctif immédiat.
   - **Hors périmètre** : produit absent du parc ou exclusion de la fiche besoin.
4. Mets à jour (ou crée) les fiches concernées dans `coffre/<Produit ou Sujet>.md` en conservant le modèle (`type`, `statut`, `sources`, `maj`, lien `[[Parc Web & Serveurs]]`) et ajoute une nouvelle ligne datée dans `## Historique` avec le lien source exact, sans modifier `## Notes personnelles`.
5. Écris le brouillon dans `brouillons/brief-AAAA-MM-JJ.md` (date du fichier semaine ou du jour) en français, **300 mots maximum**, en respectant cette structure exacte :
   - Titre niveau 1 : `# Brief de veille — Semaine du AAAA-MM-JJ`
   - `## Urgent` : une puce `- ` par élément urgent avec produit, identifiant, action attendue, échéance si présente dans le fichier, et lien exact. (Si aucun élément urgent, écris `Aucun élément urgent cette semaine.` sans puce `- `.)
   - `## À lire` : une puce `- ` par élément à lire avec le lien exact.
   - Optionnel : `Hors périmètre cette semaine : ...` sans détailler.
   - Termine obligatoirement par : `Brief généré automatiquement, relu par : ____`

## Règles strictes d'exactitude
- Recopie les identifiants (CVE, produit, version) **caractère par caractère** depuis le fichier JSON.
- Chaque ligne d'élément doit finir par le **lien exact** présent dans le fichier JSON.
- N'ajoute **aucune information absente** des fichiers (aucun score CVSS, gravité ou date inventés). En cas de doute, écris `à vérifier`.
