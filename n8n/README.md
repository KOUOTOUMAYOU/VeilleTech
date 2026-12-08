# Documentation du workflow de collecte n8n

## 1. Objectif

Le workflow `collecte.json` automatise la collecte quotidienne de vulnérabilités et d'avis de sécurité concernant le parc Web et Serveurs.

Il permet de :
- Collecter des informations issues de sources de cybersécurité.
- Normaliser les données.
- Filtrer les informations récentes.
- Éliminer les doublons.
- Classer les éléments à l'aide d'une IA.
- Envoyer une alerte Telegram pour les éléments urgents.
- Ajouter les résultats au registre Google Sheets.

La qualification définitive reste soumise au contrôle humain.

## 2. Sources utilisées

| Source | Format | Utilisation |
|---|---|---|
| CISA KEV | JSON | Vulnérabilités dont l'exploitation est connue |
| CERT-FR | RSS | Avis de sécurité français |
| GitHub Security Advisories | API JSON | Alertes concernant les dépendances et logiciels |

Les sources complémentaires sont décrites dans le fichier `../sources.md`.

## 3. Déclenchement

Le workflow dispose de deux déclencheurs :

- Déclenchement automatique quotidien à 8 h.
- Déclenchement manuel pour les tests et les opérations ponctuelles.

Le fuseau horaire doit être vérifié dans les paramètres de l'instance n8n avant de considérer l'horaire comme validé.

## 4. Étapes du traitement

1. Interroger CISA KEV, CERT-FR et GitHub Security Advisories.
2. Normaliser les données en champs communs : source, type, titre, lien, date et résumé.
3. Pour CISA KEV, sélectionner les vulnérabilités ajoutées au catalogue au cours des sept derniers jours.
4. Regrouper les trois sources.
5. Filtrer les éléments datant de moins de sept jours.
6. Éliminer les éléments déjà rencontrés en utilisant leur lien.
7. Limiter le nombre d'éléments transmis à la classification.
8. Classer les éléments par IA : urgent, à lire ou hors sujet.
9. Envoyer les alertes urgentes sur Telegram.
10. Ajouter les éléments classés au registre Google Sheets.

## 5. Configuration requise

- Une instance n8n fonctionnelle.
- Un accès réseau aux sources utilisées.
- Un credential Google configuré pour accéder au registre.
- Un credential Telegram pour les alertes.
- Un credential du modèle Google Gemini utilisé par le classificateur.
- Un Google Sheets accessible avec les colonnes attendues.

Les credentials doivent être configurés dans n8n. Les secrets ne doivent jamais être enregistrés dans le dépôt Git.

## 6. Importation

1. Ouvrir l'interface n8n.
2. Créer ou ouvrir un workflow.
3. Utiliser l'option d'importation depuis un fichier.
4. Sélectionner `collecte.json`.
5. Vérifier les credentials de chaque nœud concerné.
6. Vérifier les destinations Telegram et Google Sheets.
7. Vérifier le fuseau horaire.
8. Exécuter les tests avant activation.

## 7. Tests à réaliser

| Test | Action | Résultat attendu |
|---|---|---|
| Import | Importer le fichier JSON | Workflow chargé sans erreur |
| Déclenchement manuel | Lancer une exécution manuelle | Début de l'exécution |
| CISA KEV | Exécuter la requête HTTP | Réponse JSON exploitable |
| CERT-FR | Exécuter la lecture RSS | Articles récupérés ou flux vide sans erreur |
| GitHub | Exécuter la requête API | Réponse JSON exploitable |
| Normalisation | Examiner les données après traitement | Champs communs présents |
| Filtrage temporel | Vérifier les dates | Éléments anciens écartés |
| Déduplication | Rejouer des éléments connus | Doublons reconnus |
| Classification | Tester les catégories | Catégorie produite par l'IA |
| Telegram | Tester un élément urgent | Notification reçue |
| Google Sheets | Ajouter un élément de test | Ligne ajoutée au registre |

Ne déclarer un test réussi qu'après observation de son résultat réel.

## 8. Points de vigilance

- L'API GitHub peut limiter les requêtes non authentifiées.
- Le classificateur IA peut produire une classification erronée.
- Le filtre temporel dépend de la qualité des dates reçues.
- Le mécanisme de déduplication doit être vérifié lors des exécutions successives.
- La disponibilité des credentials conditionne les sorties Telegram et Google Sheets.
- Le fuseau horaire de l'instance doit être confirmé.
- Les données produites par l'IA nécessitent une validation humaine.

## 9. Sécurité

- Ne jamais versionner de clés API, tokens ou fichiers de credentials.
- Ne pas publier les identifiants privés des destinations.
- Utiliser des credentials n8n plutôt que des secrets dans les nœuds.
- Vérifier les exports JSON avant leur partage.
- Contrôler les permissions du registre Google Sheets et du bot Telegram.

## 10. Maintenance

Lors d'une évolution du workflow :

1. Modifier le workflow sur une branche dédiée.
2. Tester les nœuds concernés.
3. Exporter le JSON actualisé.
4. Mettre à jour cette documentation.
5. Vérifier qu'aucun secret n'est présent.
6. Soumettre les modifications en Pull Request.
