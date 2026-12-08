# Bilan critique — Veille Technologique B3 Cybersécurité

**Binôme :** Ayano (Pôle Data & Automatisation n8n) & Bako (Pôle IA Hermes, Obsidian & Notion)  
**Période :** Décembre 2026  
**Spécialité :** Cybersécurité — Parc Web & Serveurs

---

## 1. Chiffres clés

| Indicateur | Valeur |
|------------|--------|
| Sources surveillées | 13 (3 automatisées : CISA KEV, CERT-FR, GitHub Advisories) |
| Éléments collectés (semaine 50) | 2 éléments retenus sur 2 traités |
| Taux de rétention IA | 100 % (2/2 classés "à lire" par Gemini) |
| Taux d'accord IA / humain | 100 % (décisions humaines conformes au classement IA) |
| Éléments urgents détectés | 0 cette semaine |
| Délai moyen collecte → publication | ~25 heures (collecte lundi 8h → publication lundi 9h + relecture) |
| Nombre de commits Git par brief | 2 (brouillon brut + version relue) |
| Workflows n8n actifs | 3 (collecte, export hebdo, publication) |

---

## 2. Ce qui a bien fonctionné

- **Automatisation de bout en bout** : la chaîne collecte → Google Sheets → export JSON → Hermes → Notion fonctionne sans intervention manuelle entre chaque étape.
- **Classement IA fiable** : Gemini a correctement identifié les 2 éléments retenus comme "à lire" (Samba et Shibboleth Service Provider), conformément au périmètre défini dans `fiche-besoin.yaml`.
- **Traçabilité Git** : la règle des 2 commits distincts (brouillon brut / version relue) permet de mesurer concrètement la valeur ajoutée de la relecture humaine.
- **Sécurité** : aucun secret (token, clé API, compte de service) n'a été versionné dans le dépôt Git.
- **Publication automatique** : le workflow 3 détecte le fichier dans `valides/` et publie dans Notion + notifie sur Telegram sans action supplémentaire.

---

## 3. Limites identifiées

### Limites techniques
- **Dépendance au modèle Gemini** : le classement IA peut échouer en cas de quota dépassé ou de panne de l'API. Une solution de repli (classement manuel) devrait être prévue.
- **Faux positifs possibles** : des éléments hors périmètre peuvent passer le filtre IA si le résumé mentionne des mots-clés du parc (ex. "Linux" dans un contexte non pertinent).
- **Faux négatifs possibles** : des vulnérabilités critiques sur des produits du parc peuvent être classées "hors sujet" si le titre ne mentionne pas explicitement le produit.
- **Lecture de fichiers locaux** : le nœud `readWriteFile` de n8n nécessite un montage Docker explicite (`N8N_RESTRICT_FILE_ACCESS_TO`), ce qui rend le déploiement plus complexe.

### Limites méthodologiques
- **Échantillon réduit** : avec seulement 2 éléments retenus sur une semaine, le taux d'accord IA/humain de 100 % n'est pas statistiquement représentatif. Un bilan sur 4 à 6 semaines serait nécessaire.
- **Couverture partielle** : seules 3 des 13 sources sont automatisées. Les 10 autres (Debian DSA, Ubuntu USN, Drupal, WordPress, NVD, EPSS, etc.) sont consultées manuellement lors de la qualification, ce qui représente une charge de travail non négligeable.
- **Périmètre figé** : la `fiche-besoin.yaml` est mise à jour mensuellement. Entre deux révisions, des produits nouvellement ajoutés au parc réel ne sont pas couverts.

### Limites organisationnelles
- **Dépendance au binôme** : si l'un des deux membres ne fait pas sa partie (qualification Sheets ou relecture brief), toute la chaîne est bloquée.
- **Relecture chronophage** : la vérification de chaque CVE, lien et date prend du temps et ne peut pas être entièrement automatisée sans risque d'erreur.

---

## 4. Améliorations envisagées

- **Automatiser plus de sources** : intégrer Debian DSA et Ubuntu USN dans le workflow de collecte.
- **Enrichissement CVSS/EPSS** : ajouter un appel à l'API NVD pour récupérer le score CVSS et l'API EPSS pour la probabilité d'exploitation, et les afficher dans le brief.
- **Alertes Slack/Discord** : ajouter un canal de notification supplémentaire pour toucher l'équipe là où elle travaille.
- **Dashboard Notion** : transformer la page `Radar` en tableau de bord avec des vues filtrées par produit et par niveau de priorité.
- **Évaluation du taux d'accord** : mettre en place un suivi automatique du taux d'accord IA/humain dans Google Sheets pour mesurer la fiabilité du classement sur la durée.

---

*Bilan rédigé par : Valdes — Décembre 2026*
