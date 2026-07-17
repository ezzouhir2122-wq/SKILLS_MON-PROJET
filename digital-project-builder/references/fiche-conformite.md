# Fiche Type de Conformité Réglementaire — Arabic AI Agents Academy

Applicable à toute application web utilisant un LLM ou une API IA tierce.

**Rappel :** En tant que responsable de traitement, les autres acteurs impliqués dans le traitement, le stockage ou le transit des données personnelles sont considérés des "sous-traitants".

---

## I. Situation — À remplir pour chaque projet

### Aperçu du projet
- Contexte et description du projet
- Périmètre et finalités du traitement des données
- Technologies utilisées
- Architecture de traitement : lecture seule ou écriture ? Données stockées ou en transit ?
- Phase du projet (conception, développement, déploiement, exploitation)

### Rôles
- Identification du responsable de traitement
- Identification des sous-traitants (impliqués dans le stockage, traitement ou transit des données)
- Délégué interne à la Protection des Données (DPO) s'il est désigné

### Cartographie des données
- Nature des données collectées : personnelles, sensibles, spéciales, anonymisées, pseudonymisées ?
- Lieux de stockage, de traitement et de transit
- Catégories des utilisateurs (clients, employés, tiers, mineurs, etc.)
- Sources des données (collecte directe, tiers, données publiques, etc.)
- Flux de données : entrées, sorties, transferts internationaux
- Durées de conservation
- Mesures de sécurité appliquées

---

## II. Socles de conformité réglementaire

### 2.1. Loi 09-08 (Maroc)

#### A — Données personnelles

**Données sensibles :**
- Origine raciale ou ethnique
- Opinions politiques
- Convictions religieuses ou philosophiques
- Appartenance syndicale
- Données relatives à la santé, y compris génétiques

**Données non-sensibles (ordinaires) :**
- Données d'identification directe (nom, prénom)
- Données de contact et localisation (adresse email)
- Données professionnelles et académiques (poste, CV)
- Données financières et de transaction (historique factures)
- Données de connexion et d'usage numérique (adresse IP)

**Données à traitement exceptionnel :**
- Numéro de CIN : l'article 12 (alinéa 1-e) classe le numéro de CIN dans le régime de l'autorisation préalable
- Données de géolocalisation en temps réel : autorisation préalable requise (intrusion forte dans la vie privée)
- Données judiciaires : l'article 49 restreint leur traitement aux autorités publiques et auxiliaires de justice

#### B — Rôle juridique
- **Responsable du traitement** : celui qui détermine quelles données sont collectées, les finalités et les moyens
- **Sous-traitant** : celui qui traite des données pour le compte du responsable

#### C — Types d'obligations

**Déclaration préalable** (cas ordinaires) — récépissé sous 24h, traitement peut démarrer dès réception :
- Formulaire de Déclaration simplifiée (F214)
- Formulaire de Déclaration normale (F211)

**Autorisation préalable** (données sensibles et cas exceptionnels) — réponse sous 2 mois :
- Demande d'autorisation simplifiée (F113)
- Demande d'autorisation normale (F112)

**Transfert de données à l'étranger :**
- Formulaire de demande de transfert (F118)
- Délibération n°236-2015 : liste des 32 pays conformes (notification suffisante) :
  Allemagne, Autriche, Belgique, Bulgarie, Canada, Chypre, Danemark, Espagne, Estonie, Finlande, France, Grèce, Hongrie, Irlande, Islande, Italie, Lettonie, Liechtenstein, Lituanie, Luxembourg, Malte, Norvège, Pays-Bas, Pologne, Portugal, République Tchèque, Roumanie, Royaume-Uni, Slovaquie, Slovénie, Suède, Suisse.

---

### 2.2. RGPD (Union Européenne)

#### A — Champ d'application
Le RGPD s'applique à toutes les structures qui collectent/traitent des données personnelles sur le territoire de l'UE. Concerne aussi les sous-traitants et les entreprises hors-UE ciblant des résidents européens.

#### B — Définition de "Donnée personnelle"
Toute information se rapportant à une personne physique identifiée ou identifiable, directement (nom) ou indirectement (numéro de téléphone, adresse IP, voix, image). L'identification peut résulter du croisement de données.

#### C — Clauses Contractuelles Types (CCT)
Les CCT (Standard Contractual Clauses / SCCs) sont des modèles de contrats approuvés par la Commission européenne permettant le transfert légal de données hors UE. En les intégrant dans un DPA sans modification, l'entreprise étrangère (ex: Anthropic) s'engage à respecter le niveau RGPD.

En signant les CCT, une agence marocaine s'engage contractuellement à respecter les grands principes du RGPD.

---

### 2.3. AI Act (Union Européenne)

#### A — Objectif
Le RGPD protège les données personnelles. L'AI Act encadre les systèmes d'IA selon leur niveau de risque pour les droits fondamentaux, la sécurité et la santé.

#### B — Classification des risques IA

| Niveau | Exemples | Obligations |
|---|---|---|
| Risque Inacceptable (Interdit) | Social scoring, manipulation comportementale, reconnaissance biométrique temps réel en espace public | Interdit |
| Haut Risque | Recrutement (CV screening), crédit bancaire, éducation, infrastructures critiques | Obligations lourdes |
| Risque Limité | Chatbots, générateurs d'images/textes, systèmes de recommandation | Obligation de transparence |
| Risque Minimal | Filtres anti-spam, jeux vidéo | Aucune obligation spécifique |

---

### 2.4. PDPL KSA (Arabie Saoudite)

#### A — Champ d'application
La loi s'applique au territoire saoudien avec **portée extraterritoriale** : vise aussi le traitement de données de résidents saoudiens par des entités à l'étranger.

#### B — Classification des données

**1. Données Personnelles Générales** — toute information permettant d'identifier directement ou indirectement un individu. Régime : consentement standard, note de confidentialité claire.

**2. Données Personnelles Sensibles** — santé/médicales, génétiques, biométriques, origine ethnique/tribale, opinions politiques, croyances religieuses, casiers judiciaires. Régime ultra-strict : consentement explicite obligatoire, chiffrement généralement obligatoire, restrictions sur le profilage.

**3. Données Bancaires et Financières** — numéros de cartes, relevés, historiques de crédit. Régime : contrôle d'accès renforcé, signalement ultra-rapide en cas de faille.

**4. Données des Enfants** (< 18 ans) — consentement du tuteur légal obligatoire, minimisation maximale, interdiction stricte du marketing direct ciblé.

---

### 2.5. PDPL EAU / Loi fédérale n° 45 de 2021

#### A — Champ d'application
S'applique aux entités établies aux EAU et aux responsables de traitement à l'étranger traitant des données de résidents émiriens. **Attention** : les zones franches DIFC et ADGM ont leurs propres lois indépendantes.

#### B — Classification des données

**1. Données Personnelles Générales** — nom, voix, photo, Emirates ID, coordonnées géographiques, identifiants électroniques. Régime : consentement standard ou exceptions légales.

**2. Données Personnelles Sensibles** — origine familiale/ethnique/raciale, opinions politiques/religieuses/philosophiques, données de santé, biométriques, génétiques, condamnations pénales. Régime : chiffrement systématique E2E, cloisonnement des accès, DPIA préalable obligatoire.

**3. Données Personnelles Financières** — comptes bancaires, cartes crédit/débit, historiques de transactions, scores de crédit. Régime : auditabilité stricte, signalement immédiat au UAE Data Office en cas de compromission.

---

## III. Démarches administratives, juridiques et techniques

### Démarches communes vis-à-vis des organes de régulation
- Préparer les contrats de sous-traitance (clauses contractuelles)
- Constituer, déposer et suivre le traitement du dossier
- Prévoir une mise à jour en cas de modification substantielle du traitement
- Assurer la veille réglementaire
- Se préparer aux contrôles et audits éventuels
- Procédure de notification des violations de données
- Procédure pour répondre aux requêtes des utilisateurs
- Vérifier si le pays d'origine des utilisateurs accepte le consentement explicite comme condition suffisante au transfert

### Démarches vis-à-vis de la CNDP (Maroc)
- Qualifier le régime applicable : déclaration ou autorisation préalable ?
- Demander l'accompagnement de la CNDP en cas de besoin

### Démarches vis-à-vis de la CNIL (si RGPD applicable)
- Signer les Clauses Contractuelles Types
- Vérifier l'obligation de notification ou d'enregistrement
- Réaliser et déposer l'analyse d'impact si requise
- Tenir le registre de traitement à jour
- Consulter la CNIL si risque élevé après audit

### Démarches vis-à-vis SDAIA (Arabie Saoudite)
- Désignation d'un représentant légal en Arabie saoudite
- Enregistrement auprès de la SDAIA
- Exécution des directives sur le transfert de données hors du Royaume

### Démarches vis-à-vis UAE Data Office (Emirats)
- Intégrer des clauses contractuelles contraignantes (similaires aux CCT)
- Réaliser une analyse d'impact du transfert des données
- Formaliser un contrat binding si le pays n'est pas sur la liste d'adéquation

### Démarches vis-à-vis du développeur sous-traitant
- Signature d'une clause contractuelle d'obligations de sécurité (DPA)

### Démarches vis-à-vis des fournisseurs (hébergement, API IA, autres)
- Consulter et archiver le DPA du fournisseur
- Vérifier la politique de rétention des données
- Vérifier le mécanisme de transfert international applicable
- **Exemple Anthropic** : le DPA (avec CCT) est automatiquement intégré aux CGU Commerciales → https://www.anthropic.com/legal/data-processing-addendum

### Démarches internes
- Vérifier que chaque DPA couvre toutes les catégories de données transmises
- Établir les contrats de sous-traitance
- Publier la politique de confidentialité mentionnant les fournisseurs IA
- Afficher une mention de la nature IA avec supervision humaine
- Mettre en place un consentement explicite (case à cocher distincte)
- Appliquer les mesures de sécurité techniques
- Créer/mettre à jour le registre des activités de traitement
- Plan de gestion des incidents et violations
- Procédures de réponse aux droits des personnes
- Audit interne de conformité + plan de remédiation

---

## IV. Obligations du développeur sous-traitant

1. **Obligation de sécurité et confidentialité** : mesures techniques pour la protection des données
2. **Interdiction d'usage propre** : ne jamais utiliser les données des clients pour ses propres besoins
3. **Contrat écrit** obligatoire stipulant : action uniquement sur instructions du responsable, exécution des démarches réglementaires, mandat pour la stricte exécution technique

---

## V. DPA d'Anthropic

- Le DPA (Data Processing Addendum) encadre le traitement et la sécurité des données
- L'Annexe 3 intègre les CCT de l'UE
- Contrat par adhésion : s'applique automatiquement en acceptant les CGU Commerciales
- Lien : https://www.anthropic.com/legal/data-processing-addendum
- Pour archiver : télécharger en PDF + ajouter preuve d'utilisation (facture API)

---

## VI. Droits des utilisateurs

- **Information** : savoir ce qu'on fait de ses données
- **Accès** : voir les données détenues
- **Rectification** : corriger les données
- **Limitation** : bloquer le traitement
- **Opposition** : refuser le traitement
- **Effacement** : supprimer les données
- **Portabilité** : récupérer ses données dans un format exploitable
- **Décision automatisée** : refuser qu'une machine décide seule

---

## VII. Liens utiles

### Loi 09-08 / CNDP
- Texte intégral : https://www.cndp.ma/loi-09-08/
- Accompagnement : https://www.cndp.ma/demande-daccompagnement/
- Formulaires : https://www.cndp.ma/procedures-de-notification-process/
- Mentions types : https://www.cndp.ma/mentions-types/

### RGPD / CNIL
- Texte officiel : https://www.cnil.fr/fr/reglement-europeen-protection-donnees
- RGPD complet : https://gdpr-info.eu/
- Logiciel d'analyse d'impact : https://www.cnil.fr/fr/outil-pia-telechargez-et-installez-le-logiciel-de-la-cnil

### AI Act
- https://artificialintelligenceact.eu/fr/
- https://ai-act-service-desk.ec.europa.eu/fr

### PDPL KSA / SDAIA
- https://www.dataguidance.com/jurisdictions/saudi-arabia

### PDPL EAU / UAE Data Office
- https://www.dataguidance.com/jurisdictions/united-arab-emirates-federal

### Anthropic
- DPA : https://www.anthropic.com/legal/data-processing-addendum
- Trust Center : https://trust.anthropic.com/
- Compliance API : https://support.claude.com/en/articles/13015708-access-the-compliance-api
