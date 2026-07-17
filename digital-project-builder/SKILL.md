---
name: digital-project-builder
description: >
  Génère la structure complète d'un projet digital (SaaS, App Web, Mobile, Site Web, Agent IA, Automatisation, API Backend) en une seule passe : backend/, frontend/, config/.env, securite/ (12 sections + LLM OWASP + Agents IA), conformite/ (CNDP Maroc, RGPD, AI Act, PDPL KSA, PDPL UAE), docs-projet/ (cahier des charges, roadmap, instructions) et CLAUDE.md (8 règles).
  DÉCLENCHER DÈS QUE l'utilisateur dit : "crée un projet", "nouveau projet", "monte l'app", "structure pour", "initialise", "lance le projet", "setup projet", "squelette", "scaffold", "bootstrap", "génère la structure", "app [nom]", "site [nom]", "saas [nom]", "agent [nom]", "api [nom]", "mobile [nom]", "create project", "new app", "build an app", ou toute demande de création de projet digital.
---

# Digital Project Builder — Générateur Universel de Projets Digitaux

Génère en **une seule passe** la structure complète d'un projet digital professionnel,
avec sécurité exhaustive et conformité multi-réglementaire intégrées.

---

## ÉTAPE 0 — Détection du Type de Projet

Extraire depuis le message de l'utilisateur :

| Signal | Type |
|---|---|
| "landing", "vitrine", "site web", "portfolio", "site" | `site-web` |
| "saas", "plateforme", "multi-utilisateurs", "abonnement" | `saas` |
| "app web", "application web", "dashboard", "interface" | `app-web` |
| "mobile", "ios", "android", "react native", "flutter" | `app-mobile` |
| "n8n", "workflow", "automatisation", "pipeline", "zapier" | `automation` |
| "agent", "chatbot", "assistant", "IA", "llm", "rag" | `ai-agent` |
| "api", "backend", "rest", "microservice", "endpoint" | `api-backend` |
| Aucun signal clair | `custom` |

Extraire aussi :
- **Nom du projet** → depuis le message, sinon générer un nom kebab-case logique
- **Stack probable** → déduire depuis les mots-clés (Next.js, Supabase, Python, n8n, etc.)
- **Objectif** → reformuler en une phrase

Si ambiguïté sur le nom seulement → poser UNE question, puis tout générer.

---

## ÉTAPE 1 — Vérification Anti-Écrasement

```bash
if [ -d "[nom-projet]" ]; then
  echo "Dossier existant détecté — arrêt. Renommer ou supprimer d'abord."
  exit 1
fi
```

---

## ÉTAPE 2 — Structure Complète du Projet

Créer tous les fichiers d'un coup. Chaque fichier contient du contenu réel — jamais vide, jamais "TODO".

### Arborescence Universelle

```
[nom-projet]/
│
├── CLAUDE.md                         ← Fichier de commande (8 règles, voir §A)
├── README.md                         ← Description projet (voir §B)
├── .gitignore                        ← Complet selon le type
│
├── docs-projet/                      ← Cahier des charges & pilotage
│   ├── cahier-des-charges.md         ← Specs fonctionnelles et techniques
│   ├── instructions.md               ← Consignes de développement
│   ├── roadmap.md                    ← Phases, jalons, deadlines
│   ├── stack.md                      ← Stack technique + justification
│   └── brief-client.md              ← Contexte client / audience cible
│
├── backend/                          ← Code serveur
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── services/
│   │   └── utils/
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   └── package.json                  ← ou requirements.txt selon la stack
│
├── frontend/                         ← Code client
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── hooks/
│   │   ├── utils/
│   │   └── lib/
│   ├── public/
│   │   └── assets/
│   └── package.json
│
├── config/                           ← Configuration & secrets
│   ├── .env.example                  ← Variables d'environnement typées (voir §E)
│   ├── .env.local.example            ← Overrides locaux
│   └── env-guide.md                  ← Guide de chaque variable
│
├── securite/                         ← Dossier sécurité complet
│   ├── SECURITY.md                   ← Fiche sécurité complète (voir §C)
│   ├── checklist-securite.md         ← Checklist avant déploiement
│   └── llm-agent-security.md        ← Règles sécurité LLM + Agents IA
│
├── conformite/                       ← Dossier conformité réglementaire
│   ├── COMPLIANCE.md                 ← Vue d'ensemble conformité (voir §D)
│   ├── loi-09-08-maroc.md            ← Conformité CNDP Maroc
│   ├── rgpd-europe.md                ← Conformité RGPD / CNIL
│   ├── ai-act-europe.md              ← Classification AI Act
│   ├── pdpl-ksa.md                   ← Conformité Arabie Saoudite
│   ├── pdpl-uae.md                   ← Conformité Emirats Arabes Unis
│   ├── demarches-administratives.md  ← Démarches vis-à-vis des régulateurs
│   ├── droits-utilisateurs.md        ← Droits des personnes concernées
│   └── liens-utiles.md              ← Liens officiels (CNDP, CNIL, SDAIA, etc.)
│
├── tests/                            ← Tests globaux
│   └── .gitkeep
│
├── docs/                             ← Documentation technique
│   └── .gitkeep
│
└── .tmp/                             ← Temporaires (non commité)
    └── .gitkeep
```

### Dossiers spécifiques par type

**Pour `app-mobile`** — ajouter :
```
mobile/
├── ios/
├── android/
├── shared/
│   ├── components/
│   ├── navigation/
│   ├── services/
│   └── stores/
└── assets/
```

**Pour `automation`** — ajouter :
```
workflows/
├── exports/          ← JSON des workflows
└── screenshots/
scripts/
├── triggers/
└── processors/
```

**Pour `ai-agent`** — ajouter :
```
agent/
├── prompts/          ← System prompts versionnés
├── tools/            ← Définitions des outils
├── memory/           ← Gestion mémoire / RAG
└── chains/           → Pipelines / chains
data/
├── raw/
└── processed/
```

**Pour `site-web`** — le dossier `backend/` peut être allégé ou remplacé par `api/` si statique.

---

## ÉTAPE 3 — Templates des Fichiers Clés

### §A — CLAUDE.md (8 règles essentielles)

```markdown
# CLAUDE.md — [Nom du Projet]

> Fichier de commande principal. Lire en premier à chaque session.

## Contexte Projet
**Type :** [type]
**Stack :** [stack déduite]
**Objectif :** [objectif en une phrase]
**Statut :** Phase initiale

## Navigation Rapide
- `docs-projet/cahier-des-charges.md` → spécifications
- `docs-projet/roadmap.md` → phases et jalons
- `docs-projet/stack.md` → choix techniques
- `securite/SECURITY.md` → politique sécurité
- `conformite/COMPLIANCE.md` → conformité réglementaire
- `config/.env.example` → variables d'environnement

## 8 Règles Essentielles

1. **Périmètre** : l'agent travaille UNIQUEMENT dans le dossier projet, jamais ailleurs.
2. **Lister l'existant** : toujours vérifier ce qui existe avant de créer ou modifier.
3. **Nommage** : préfixer les fichiers avec leur contexte (ex. `rdv_`, `facture_`) pour éviter les conflits.
4. **Licences** : n'installer que des bibliothèques sous licence permissive (MIT, Apache 2.0, BSD).
5. **Services autorisés** : utiliser uniquement les prestataires validés (hébergeur conforme, CMP cookies).
6. **Outils externes** : tout outil externe doit être validé avant usage.
7. **Aucun secret dans le code** : clés d'API et mots de passe UNIQUEMENT via .env.
8. **Anti-boucle** : si la même erreur se répète 5 fois → s'arrêter et alerter.

## Démarrage de Session
1. Lire ce fichier
2. Consulter `docs-projet/roadmap.md` pour le focus actuel
3. Vérifier la tâche en cours
4. Traiter la demande

## Fin de Session
1. Documenter le travail fait
2. Mettre à jour la roadmap si nécessaire
3. Archiver les fichiers obsolètes
```

### §B — README.md

```markdown
# [Nom du Projet]

> [Objectif en une phrase]

## Description
[Description du projet selon le type et le contexte]

## Stack Technique
[Stack déduite]

## Démarrage Rapide
\`\`\`bash
cp config/.env.example config/.env
# Remplir les variables dans config/.env
npm install  # ou pip install -r requirements.txt
npm run dev  # ou python main.py
\`\`\`

## Structure du Projet
- `docs-projet/` — Cahier des charges, instructions, roadmap
- `backend/` — Code serveur
- `frontend/` — Code client
- `config/` — Variables d'environnement
- `securite/` — Politique de sécurité
- `conformite/` — Conformité réglementaire (CNDP, RGPD, AI Act, PDPL)

## Documentation
- `CLAUDE.md` — Règles pour l'agent IA
- `securite/SECURITY.md` — Politique de sécurité complète
- `conformite/COMPLIANCE.md` — Conformité multi-juridictions

## Licence
Propriétaire — [Nom du propriétaire]
```

### §C — securite/SECURITY.md

Générer la fiche de sécurité complète en 12 sections. Lire `references/fiche-securite.md` pour le contenu détaillé de chaque section et l'adapter au projet. Les 12 sections obligatoires sont :

1. **Mesures de planification** — vérification dépendances (sécurité, licence, taille), vérification intégrations (fiabilité, DPA, localisation, coût), cadrage Claude Code (8 règles)
2. **Mesures de développement** — validation étapes, conformité dépendances, tests, sauvegarde GitHub
3. **Procédés de sauvegarde** — code sur GitHub, config sur GitHub privé, données avec sauvegardes auto
4. **Chiffrement en transit** — HTTPS sur tous les endpoints, renouvellement auto certificats SSL/TLS
5. **Clés secrètes & mots de passe** — .env uniquement, .gitignore, pas de secrets côté frontend, permissions minimales, hashage, filtrage logs/URLs
6. **Contrôle d'accès** — moindre privilège, révocation immédiate, 2FA sur accès sensibles
7. **Sécurité anti-intrusion** — CSRF tokens, CORS whitelist, WAF
8. **Maintenance** — préventive (audit dépendances, alertes SSL), corrective (patch vulnérabilités), évolutive (mise à jour politiques)
9. **Gestion des messages d'erreur** — pas de détails techniques côté client, logs serveur, handler global
10. **Threat Modeling** — contournement d'étape, rate limiting, valeurs invalides, double soumission, champs vides
11. **Sécurité LLM** — les 10 risques OWASP LLM (LLM01 injection de prompt → LLM10 consommation excessive)
12. **Sécurité Agents IA** — les 10 risques agents (AGENT01 boucles malveillantes → AGENT10 comportement fantôme)

### §D — conformite/COMPLIANCE.md

Générer la vue d'ensemble de conformité. Lire `references/fiche-conformite.md` pour le contenu détaillé. Chaque sous-fichier dans `conformite/` couvre une juridiction spécifique :

- **loi-09-08-maroc.md** — Classification données personnelles (sensibles, ordinaires, exceptionnelles : CIN, géolocalisation, judiciaires), rôles juridiques, types d'obligations (déclaration F214/F211, autorisation F113/F112, transfert F118), liste des 32 pays conformes
- **rgpd-europe.md** — Champ d'application, définition donnée personnelle, Clauses Contractuelles Types (CCT/SCCs), obligations
- **ai-act-europe.md** — Classification risques IA (inacceptable, haut, limité, minimal), obligations par niveau
- **pdpl-ksa.md** — Portée extraterritoriale, 4 catégories de données (générales, sensibles, financières, enfants), régimes stricts
- **pdpl-uae.md** — Portée extraterritoriale, exception zones franches DIFC/ADGM, données sensibles, données financières
- **demarches-administratives.md** — Démarches CNDP, CNIL, SDAIA, UAE Data Office, sous-traitants, fournisseurs API/hébergement, démarches internes
- **droits-utilisateurs.md** — Information, accès, rectification, limitation, opposition, effacement, portabilité, décision automatisée
- **liens-utiles.md** — Tous les liens officiels (CNDP, CNIL, AI Act, SDAIA, UAE Data Office, DPA Anthropic)

### §E — config/.env.example (adapté par type)

Générer les variables d'environnement pertinentes selon le type détecté :

**Pour app-web / saas / site-web :**
```env
# === CONFIGURATION ===
NODE_ENV=development
APP_URL=http://localhost:3000
APP_SECRET=your-secret-key-here

# === BASE DE DONNÉES ===
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_KEY=your-service-key

# === AUTH ===
JWT_SECRET=your-jwt-secret

# === APIs EXTERNES ===
ANTHROPIC_API_KEY=sk-ant-...
STRIPE_SECRET_KEY=sk_test_...

# === EMAIL ===
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your@email.com
SMTP_PASS=your-password

# === MONITORING ===
SENTRY_DSN=https://...@sentry.io/...
LOG_LEVEL=info
```

**Pour ai-agent :**
```env
# === LLM ===
ANTHROPIC_API_KEY=sk-ant-...
MODEL_NAME=claude-sonnet-4-6
MAX_TOKENS=4096
TEMPERATURE=0.7

# === RAG / MÉMOIRE ===
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_SERVICE_KEY=your-service-key

# === OUTILS AGENT ===
TAVILY_API_KEY=tvly-...

# === DÉPLOIEMENT ===
PORT=8000
```

**Pour automation :**
```env
# === N8N / WORKFLOW ===
N8N_HOST=localhost
N8N_PORT=5678
WEBHOOK_BASE_URL=https://your-domain.com
WEBHOOK_SECRET=your-secret

# === INTÉGRATIONS ===
SLACK_BOT_TOKEN=xoxb-...
ANTHROPIC_API_KEY=sk-ant-...
```

**Pour api-backend :**
```env
# === API ===
PORT=8000
API_VERSION=v1
ALLOWED_ORIGINS=http://localhost:3000

# === DATABASE ===
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
REDIS_URL=redis://localhost:6379

# === SÉCURITÉ ===
API_KEY=your-api-key
JWT_SECRET=your-jwt-secret
RATE_LIMIT_PER_MINUTE=60
```

**Pour app-mobile :**
```env
# === APP ===
API_BASE_URL=http://localhost:8000/api/v1
APP_SCHEME=myapp

# === AUTH ===
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your-anon-key

# === PUSH NOTIFICATIONS ===
FIREBASE_PROJECT_ID=your-project-id
EXPO_ACCESS_TOKEN=your-token
```

### §F — .gitignore

```gitignore
# === SECRETS ===
.env
.env.local
.env.*.local
config/.env
config/.env.local
credentials.json
*.pem
*.key
*.p12

# === NODE.JS ===
node_modules/
dist/
build/
.next/
.nuxt/

# === PYTHON ===
__pycache__/
*.py[cod]
.venv/
venv/
*.egg-info/

# === MOBILE ===
*.apk
*.ipa
.expo/

# === TEMPORAIRES ===
.tmp/
*.log
*.bak
*.swp

# === OS ===
.DS_Store
Thumbs.db

# === IDE ===
.vscode/settings.json
.idea/

# === TESTS ===
coverage/
htmlcov/
```

---

## ÉTAPE 4 — Remplissage docs-projet/

### docs-projet/cahier-des-charges.md
```markdown
# Cahier des Charges — [Nom du Projet]

**Date :** [date du jour]
**Type :** [type détecté]
**Statut :** Rédaction initiale

## 1. Contexte et Objectif
[Description complète déduite du contexte utilisateur]

## 2. Périmètre Fonctionnel
### Fonctionnalités Phase 1 (MVP)
- [ ] [Fonctionnalité 1 déduite]
- [ ] [Fonctionnalité 2 déduite]
- [ ] [Fonctionnalité 3 déduite]

### Fonctionnalités Phase 2
- [ ] [Évolution prévue]

## 3. Contraintes Techniques
- Stack : [stack déduite]
- Hébergement : [selon le type]
- Performance : [objectifs]

## 4. Contraintes Réglementaires
- Conformité CNDP (Loi 09-08) → voir `conformite/loi-09-08-maroc.md`
- Conformité RGPD → voir `conformite/rgpd-europe.md`
- Classification AI Act → voir `conformite/ai-act-europe.md`

## 5. Livrables Attendus
- [ ] MVP fonctionnel
- [ ] Documentation technique
- [ ] Tests unitaires et d'intégration
- [ ] Déploiement preview
```

### docs-projet/roadmap.md
```markdown
# Roadmap — [Nom du Projet]

## Phase 1 — Initialisation (Semaine 1-2)
- [x] Structure du projet créée
- [ ] Configuration environnement (.env)
- [ ] Installation dépendances
- [ ] Premier composant / endpoint fonctionnel

## Phase 2 — MVP (Semaine 3-6)
- [ ] Fonctionnalités core
- [ ] Authentification
- [ ] Tests de base
- [ ] Déploiement preview

## Phase 3 — Production (Semaine 7-10)
- [ ] Sécurité renforcée (audit SECURITY.md)
- [ ] Conformité validée (checklist COMPLIANCE.md)
- [ ] Tests complets
- [ ] Déploiement production

## Phase 4 — Évolution
- [ ] Retours utilisateurs
- [ ] Fonctionnalités Phase 2
- [ ] Optimisation performance
```

### docs-projet/instructions.md
```markdown
# Instructions de Développement — [Nom du Projet]

## Conventions de Code
- Langue du code : anglais
- Commentaires : français ou anglais (cohérent)
- Nommage fichiers : kebab-case
- Nommage variables/fonctions : camelCase (JS/TS) ou snake_case (Python)

## Workflow Git
- Branches : `main` (production), `dev` (développement), `feature/xxx`
- Commits : format conventionnel (`feat:`, `fix:`, `docs:`, `refactor:`)
- Review obligatoire avant merge en `main`

## Environnement
- Copier `config/.env.example` → `config/.env`
- Ne jamais commiter de secrets
- Vérifier les dépendances avant d'installer (`npm audit` / `pip-audit`)

## Sécurité
- Respecter les 12 sections de `securite/SECURITY.md`
- Valider chaque entrée utilisateur côté client ET serveur
- HTTPS obligatoire en production

## Conformité
- Consulter `conformite/COMPLIANCE.md` avant toute collecte de données
- Consentement explicite obligatoire
- Minimisation des données collectées
```

---

## ÉTAPE 5 — Git Init & Premier Commit

```bash
cd [nom-projet]
git init
git add .
git commit -m "feat: init [nom-projet] — Digital Project Builder

- Structure complète : backend/ frontend/ config/ securite/ conformite/
- CLAUDE.md avec 8 règles essentielles
- docs-projet/ : cahier des charges, instructions, roadmap, stack
- securite/ : fiche 12 sections + LLM OWASP Top 10 + Agents IA
- conformite/ : Loi 09-08, RGPD, AI Act, PDPL KSA, PDPL UAE
- config/.env.example configuré pour [type]
- .gitignore complet"
```

---

## ÉTAPE 6 — Livraison

### 1. Confirmation
```
Projet [nom] créé avec succès
Type : [type]
Stack : [stack]
Localisation : ./[nom-projet]/
```

### 2. Arborescence complète (afficher avec indentation)

### 3. Cheat Sheet
```
DÉMARRAGE RAPIDE — [NOM PROJET]

PREMIÈRE FOIS :
  cp config/.env.example config/.env
  → Remplir les variables
  npm install / pip install -r requirements.txt

DOCUMENTATION :
  docs-projet/cahier-des-charges.md → Spécifications
  docs-projet/roadmap.md → Phases et jalons
  docs-projet/instructions.md → Conventions

SÉCURITÉ :
  securite/SECURITY.md → Fiche complète 12 sections
  securite/llm-agent-security.md → Sécurité LLM + Agents

CONFORMITÉ :
  conformite/COMPLIANCE.md → Vue d'ensemble
  conformite/loi-09-08-maroc.md → CNDP Maroc
  conformite/rgpd-europe.md → RGPD / CNIL
  conformite/demarches-administratives.md → Démarches
```

---

## Règles du Skill

1. **Jamais écraser** — vérifier l'existence avant toute création
2. **Tout remplir** — aucun fichier vide ou "TODO" générique
3. **Déduire intelligemment** — type, stack, objectif depuis le contexte
4. **Une seule passe** — tout générer sans interview longue
5. **kebab-case** — tous les noms de fichiers et dossiers
6. **Secrets hors du code** — toujours via config/.env
7. **Sécurité 12 sections** — toujours complète, jamais allégée
8. **Conformité 4 juridictions** — Maroc + EU + KSA + UAE par défaut
9. **Git commit** — message descriptif complet

---

## Références

Pour le contenu détaillé des fiches sécurité et conformité, lire :
- `references/fiche-securite.md` — Fiche type de sécurité complète (12 sections + LLM + Agents)
- `references/fiche-conformite.md` — Fiche type de conformité réglementaire multi-juridictions
