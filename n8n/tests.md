# Tests et validation du projet

## 1. Validation syntaxique des workflows

| Fichier | Résultat |
|---|---|
| collecte.json | PASS - JSON valide |
| export_hebdo.json | PASS - JSON valide |
| publication.json | PASS - JSON valide |

## 2. Tests fonctionnels à exécuter dans n8n

| ID | Test | Résultat |
|---|---|---|
| T01 | Importer le workflow de collecte | À exécuter |
| T02 | Vérifier les identifiants et credentials | À exécuter |
| T03 | Exécuter manuellement la collecte | À exécuter |
| T04 | Vérifier la récupération CISA KEV | À exécuter |
| T05 | Vérifier la récupération CERT-FR | À exécuter |
| T06 | Vérifier la récupération GitHub Advisories | À exécuter |
| T07 | Vérifier la normalisation des données | À exécuter |
| T08 | Vérifier le filtrage temporel | À exécuter |
| T09 | Vérifier la déduplication | À exécuter |
| T10 | Vérifier la classification IA | À exécuter |
| T11 | Vérifier l'envoi Telegram | À exécuter |
| T12 | Vérifier l'écriture Google Sheets | À exécuter |

## 3. Limites

La validation syntaxique des fichiers JSON ne garantit pas l'exécution correcte des workflows. Les tests fonctionnels nécessitent une instance n8n configurée avec les credentials et services requis.

Les résultats fonctionnels seront renseignés après exécution réelle.
