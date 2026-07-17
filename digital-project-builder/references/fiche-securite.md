# Fiche Type de Sécurité — Arabic AI Agents Academy

Ce document est la référence complète pour générer le contenu du dossier `securite/`.
Adapter chaque section au contexte du projet (type, stack, données traitées).

---

## 1. Mesures à prendre lors de la planification

### Vérification des dépendances

| Critère | Question à se poser |
|---|---|
| Sécurité | Ce paquet existe-t-il vraiment ? Est-il maintenu et sans failles connues ? |
| Licence | La licence est-elle permissive (MIT, Apache 2.0, BSD) ? |
| Espace Disque/RAM | La bibliothèque est-elle légère en mémoire ? |

- S'assurer que les outils et bibliothèques utilisés sont à jour et activement maintenus
- Si une dépendance ne respecte pas les normes, chercher une alternative
- Figer les versions pour éviter les mises à jour non contrôlées

### Vérification des intégrations

| Critère | Question concrète |
|---|---|
| Sécurité | Le service est-il fiable, avec une connexion chiffrée ? |
| Contrat légal | Fournit-il un contrat de traitement des données (DPA) ? |
| Localisation | Où sont stockées les données ? |
| Tarification | Quel coût ? Y a-t-il un risque d'emballement de facture ? |

- Lister tous les services externes connectés et vérifier qu'ils sont sécurisés
- Si une intégration ne respecte pas les normes, chercher une alternative
- Confirmer que chaque connexion à un service nécessite une authentification

### Cadrage de Claude Code
- Définir clairement ce que l'IA a le droit de faire ou non avant de démarrer (les 8 règles)
- Documenter ces limites dans le fichier CLAUDE.md

---

## 2. Mesures à prendre lors du développement

- S'assurer du bon déroulement de chaque étape et que chaque erreur rencontrée est corrigée
- S'assurer de la conformité des dépendances nouvellement installées
- En cas de demande de validation humaine, choisir l'option recommandée
- Vérifier que les tests nécessaires sont faits à la fin de chaque étape
- Sauvegarder le projet sur GitHub avant de procéder à des révisions ou modifications

---

## 3. Procédés de sauvegarde

**Code :**
- Stocker le code sur GitHub et sur un espace distant sécurisé

**Configuration :**
- Sauvegarder les fichiers de configuration sur GitHub privé et dans un espace sécurisé

**Données :**
- Mettre en place des sauvegardes automatiques et quotidiennes
- Vérifier régulièrement que la restauration fonctionne

---

## 4. Chiffrement en transit

- Configurer HTTPS sur tous les endpoints — aucune communication en HTTP clair
- Prévoir un script de renouvellement automatique des certificats SSL/TLS

---

## 5. Clés secrètes & mots de passe

- Stocker toutes les clés et secrets dans des variables d'environnement (.env) — jamais en dur dans le code
- Ajouter .env au .gitignore avant le premier commit
- Aucune clé, token ou secret ne doit apparaître dans le code frontend
- Appliquer des permissions minimales à chaque clé
- Hacher les mots de passe avant stockage
- Filtrer les clés et tokens pour ne pas apparaître dans les logs et les URLs

---

## 6. Contrôle d'accès

### 6.1 Droits et permissions
- Appliquer le principe du moindre privilège : chaque rôle n'accède qu'aux ressources nécessaires
- Mettre en place un script ou procédure de révocation immédiate des accès en cas de départ

### 6.2 Authentification
- Opter pour la double authentification (2FA) sur tous les accès sensibles (admin, API critique)
- Jamais de mots de passe en clair dans le code

---

## 7. Sécurité anti-intrusion

- **CSRF** : générer et valider un token CSRF sur chaque requête
- **CORS** : définir une liste blanche explicite des origines autorisées — interdire `*` en production
- **WAF** : configurer un pare-feu applicatif pour filtrer les requêtes malveillantes

---

## 8. Maintenance

### 8.1 Maintenance préventive
- Générer un script d'audit des dépendances (`npm audit`, `pip-audit`) à exécuter régulièrement
- Mettre en place une alerte de renouvellement des certificats SSL/TLS avant expiration

### 8.2 Maintenance corrective
- Après chaque audit, créer une tâche de correction pour chaque vulnérabilité identifiée
- Documenter et tracer chaque incident de sécurité avec sa résolution

### 8.3 Maintenance évolutive
- Renforcer les politiques de sécurité régulièrement ou à chaque mise à jour
- Réviser les règles de sécurité en fonction de la veille de sécurité

---

## 9. Gestion des messages d'erreur

- Ne jamais exposer des détails techniques dans les réponses destinées au navigateur
- Retourner des messages d'erreur génériques côté client, logger les détails côté serveur
- Ajouter un handler global d'erreurs imprévues pour éviter les crashs silencieux

---

## 10. Threat Modeling — Mauvaise conception métier

Avant de valider chaque fonctionnalité, vérifier systématiquement :

- **Contournement d'étape** : peut-on accéder à l'étape N+1 sans passer par l'étape N ?
- **Abus à grande échelle** : existe-t-il un rate limiting sur cette fonctionnalité ?
- **Valeurs invalides** : tester avec des nombres négatifs, zéro, ou des valeurs hors limites
- **Double soumission** : implémenter un mécanisme d'idempotence ou de désactivation du bouton après soumission
- **Champs vides** : valider et rejeter explicitement tout champ obligatoire vide, côté client ET serveur

---

## 11. Sécurité LLM (OWASP Top 10 LLM)

**LLM01 – Injection de prompt**
Valider et sanitiser toutes les entrées utilisateur avant de les passer au modèle ; ne jamais exécuter d'instructions issues de contenus externes non fiables.

**LLM02 – Fuite de données sensibles**
Ne jamais inclure de données personnelles, clés API ou secrets dans les prompts ; masquer ou tokeniser les informations sensibles avant tout appel LLM.

**LLM03 – Chaîne d'approvisionnement**
Vérifier l'intégrité et la provenance de chaque dépendance, modèle ou plugin tiers (hash, signature, source officielle uniquement).

**LLM04 – Empoisonnement des données**
Auditer et valider les sources de données d'entraînement ou de RAG ; rejeter tout contenu non vérifié injecté dans le contexte du modèle.

**LLM05 – Mauvaise gestion des sorties**
Traiter chaque sortie du LLM comme non fiable : échapper, valider et sandboxer avant tout rendu HTML, exécution de code ou requête base de données.

**LLM06 – Agentivité excessive**
Appliquer le principe du moindre privilège : limiter les outils, permissions et scopes accessibles à l'agent au strict nécessaire, avec confirmation humaine pour les actions critiques.

**LLM07 – Fuite du prompt système**
Ne jamais exposer le system prompt ; n'y stocker aucune donnée sensible (infra, identifiants, logique métier critique).

**LLM08 – Vecteurs et embeddings**
Sanitiser tout document externe avant vectorisation ; isoler les espaces d'embedding par niveau de confiance et détecter les injections cachées (texte invisible, métadonnées).

**LLM09 – Désinformation / hallucinations**
Imposer une vérification humaine ou une validation par source externe pour toute sortie utilisée dans un contexte critique (juridique, médical, financier).

**LLM10 – Consommation excessive de ressources**
Implémenter rate limiting, quotas par utilisateur, timeout et alertes de coût dès le départ pour prévenir tout abus ou "Denial of Wallet".

---

## 12. Sécurité Agents IA

**AGENT01 – Boucles infinies malveillantes**
Limiter chaque flux agentique à N itérations maximum (ex: 20) ; couper et loguer automatiquement si la limite est atteinte.

**AGENT02 – Boucles infinies non intentionnelles**
Ajouter un timeout global et un détecteur de répétition sur les actions ; déclencher une sortie forcée avec rapport d'état si l'agent tourne en rond.

**AGENT03 – Détournement d'objectif**
Stocker l'objectif initial en variable immuable et vérifier à chaque étape que l'action planifiée y est alignée ; rejeter toute instruction contradictoire issue de l'environnement.

**AGENT04 – Escalade de privilèges inter-agents**
Chaque agent s'authentifie avant d'agir ; les permissions d'un sous-agent ne peuvent jamais dépasser celles de l'agent qui l'a invoqué.

**AGENT05 – Actions irréversibles non contrôlées**
Taguer chaque outil comme `reversible` ou `irreversible` dans sa définition ; imposer un checkpoint de validation humaine obligatoire avant toute action irréversible.

**AGENT06 – Mémoire empoisonnée**
Sanitiser et valider tout contenu avant écriture en mémoire long terme ; ajouter une TTL sur chaque entrée et auditer la mémoire à chaque nouvelle session.

**AGENT07 – Dérive de contexte**
Réinjecter l'objectif original dans le contexte toutes les N étapes ; déclencher une alerte et une pause si le plan d'action s'écarte de la mission initiale.

**AGENT08 – Fuite de données inter-tâches**
Isoler le contexte de chaque tâche dans un scope dédié ; purger explicitement les données sensibles dès qu'une tâche se termine avant de passer à la suivante.

**AGENT09 – Confiance aveugle en sous-agents**
Traiter chaque retour de sous-agent comme une entrée non fiable : valider le schéma, la cohérence métier et la plausibilité avant de l'utiliser.

**AGENT10 – Comportement fantôme post-tâche**
Définir un état terminal explicite pour chaque agent ; révoquer toutes les permissions, fermer les connexions et annuler les callbacks dès que cet état est atteint.
