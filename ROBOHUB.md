# ROBOHUB.md — Spécification complète pour POC Claude Code

> Ce document est la source de vérité pour construire un POC de RoboHub France.
> Stack cible : Next.js 14 (App Router) + Supabase + Tailwind CSS.
> Lire ce fichier entièrement avant d'écrire la moindre ligne de code.

---

## 1. Vision produit

**RoboHub France** est la plateforme numérique de référence de la filière robotique française.

Elle n'est **ni un LinkedIn**, **ni un Facebook** sectoriel. C'est un **hub opérationnel** — plus proche de Hugging Face ou GitHub — dont la valeur est utilitaire avant d'être sociale : trouver le bon acteur, suivre les brevets et AAP, monter un consortium.

**Positionnement** : Spécialisé + Actif (quadrant "GitHub pour la robotique française").

**Utilisateurs cibles** :
- Entreprises (startups, PME, grands groupes) — industriels, intégrateurs, éditeurs
- Laboratoires et équipes de recherche (CNRS, INRIA, universités)
- Clusters régionaux (Coboteam AuRA, Robotics Place Occitanie, Proxinnov, etc.)
- Écoles d'ingénieurs
- Investisseurs (deeptech, industriel)

**Promesse centrale** : "En 5 minutes, trouver le bon partenaire robotique en France, suivre les financements ouverts, et être visible de tout l'écosystème."

---

## 2. Architecture fonctionnelle — 3 modules pour le POC

Le POC couvre les 3 modules prioritaires identifiés. Chaque module est indépendant mais partage la même base de données.

```
RoboHub France
├── Module 1 — Annuaire vivant        (priorité P0)
├── Module 2 — Veille & Tendances     (priorité P0)
└── Module 3 — Mise en relation       (priorité P1)
```

---

## 3. Stack technique

### Frontend
- **Next.js 14** avec App Router (pas Pages Router)
- **Tailwind CSS** pour le styling — classes utilitaires uniquement, pas de CSS custom sauf exceptions
- **TypeScript** strict
- **Composants** : shadcn/ui pour les éléments de base (Button, Input, Card, Badge, Dialog, Select)
- **Icônes** : lucide-react

### Backend / BDD
- **Supabase** (PostgreSQL + Auth + Storage + Edge Functions)
- **pgvector** activé pour le matching sémantique (Module 3)
- Row Level Security (RLS) activé sur toutes les tables
- Migrations SQL dans `/supabase/migrations/`

### Auth
- Supabase Auth — magic link email (pas de mot de passe)
- Un compte utilisateur = une personne physique (référent)
- Un utilisateur peut être lié à 0 ou N organisations

### Déploiement POC
- Vercel (Next.js)
- Supabase cloud (free tier suffisant pour le POC)

### Variables d'environnement requises
```env
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

---

## 4. Schéma de base de données complet

### 4.1 Types énumérés

```sql
-- Types d'organisation
CREATE TYPE org_type AS ENUM (
  'startup',
  'pme',
  'grand_groupe',
  'laboratoire',
  'ecole',
  'cluster',
  'integrateur',
  'investisseur',
  'autre'
);

-- Tailles d'organisation
CREATE TYPE org_size AS ENUM (
  '1_10',
  '10_50',
  '50_250',
  '250_plus'
);

-- Types de besoins/offres
CREATE TYPE besoin_type AS ENUM (
  'cherche_partenaire_rd',
  'cherche_client',
  'cherche_investisseur',
  'cherche_expert',
  'offre_prestation',
  'offre_technologie',
  'recrutement'
);

-- Types de signaux de veille
CREATE TYPE signal_type AS ENUM (
  'brevet',
  'publication',
  'financement_aap',
  'levee_fonds',
  'offre_emploi',
  'evenement',
  'actualite'
);

-- Statuts de mise en relation
CREATE TYPE relation_status AS ENUM (
  'en_attente',
  'acceptee',
  'declinee',
  'expiree'
);
```

### 4.2 Tables principales

```sql
-- =====================
-- ORGANISATIONS
-- =====================
CREATE TABLE organisations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug TEXT UNIQUE NOT NULL, -- ex: "syrobo-systemes"
  nom TEXT NOT NULL,
  type org_type NOT NULL,
  description TEXT,
  region TEXT, -- ex: "Auvergne-Rhône-Alpes"
  ville TEXT,
  taille org_size,
  annee_fondation INTEGER,
  site_web TEXT,
  logo_url TEXT,
  linkedin_url TEXT,

  -- Scoring
  score_completude INTEGER DEFAULT 0 CHECK (score_completude BETWEEN 0 AND 100),
  score_expertise INTEGER DEFAULT 0, -- points accumulés via contributions

  -- Timestamps d'activité
  last_activity_at TIMESTAMPTZ DEFAULT NOW(),
  verified_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),

  -- Vecteur pour matching sémantique (pgvector)
  embedding vector(1536)
);

-- Index pour recherche full-text
CREATE INDEX idx_org_fts ON organisations
  USING gin(to_tsvector('french', nom || ' ' || COALESCE(description, '') || ' ' || COALESCE(ville, '')));

-- Index pour matching vectoriel
CREATE INDEX idx_org_embedding ON organisations USING ivfflat (embedding vector_cosine_ops);

-- =====================
-- DOMAINES (taxonomie robotique)
-- =====================
CREATE TABLE domaines (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  label TEXT NOT NULL UNIQUE,
  parent_id UUID REFERENCES domaines(id),
  niveau INTEGER DEFAULT 1, -- 1=secteur, 2=techno, 3=application
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Table de liaison organisations <-> domaines
CREATE TABLE org_domaines (
  org_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
  domaine_id UUID REFERENCES domaines(id) ON DELETE CASCADE,
  PRIMARY KEY (org_id, domaine_id)
);

-- =====================
-- CLUSTERS
-- =====================
CREATE TABLE clusters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  nom TEXT NOT NULL,
  region TEXT NOT NULL,
  site_web TEXT,
  logo_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Table de liaison organisations <-> clusters
CREATE TABLE org_clusters (
  org_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
  cluster_id UUID REFERENCES clusters(id) ON DELETE CASCADE,
  date_adhesion DATE,
  PRIMARY KEY (org_id, cluster_id)
);

-- =====================
-- CONTACTS (personnes physiques)
-- =====================
CREATE TABLE contacts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE SET NULL, -- compte Supabase Auth
  org_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
  prenom TEXT NOT NULL,
  nom TEXT NOT NULL,
  role TEXT, -- ex: "Directeur R&D", "Business Developer"
  email TEXT,
  linkedin_url TEXT,
  is_referent BOOLEAN DEFAULT FALSE, -- référent principal de l'orga
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- BESOINS & OFFRES
-- =====================
CREATE TABLE besoins_offres (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
  type besoin_type NOT NULL,
  titre TEXT NOT NULL,
  description TEXT,
  domaines_ids UUID[], -- snapshot des domaines associés
  expires_at TIMESTAMPTZ,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- SIGNAUX D'ACTIVITÉ (veille automatique + manuelle)
-- =====================
CREATE TABLE signaux (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  type signal_type NOT NULL,
  titre TEXT NOT NULL,
  description TEXT,
  url_source TEXT,
  source_nom TEXT, -- ex: "INPI", "arXiv", "Bpifrance"
  date_publication TIMESTAMPTZ,
  score_pertinence INTEGER DEFAULT 50 CHECK (score_pertinence BETWEEN 0 AND 100),
  domaines_tags TEXT[], -- tags extraits automatiquement
  orgs_mentionnees UUID[], -- orgs détectées dans le signal
  is_published BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index pour filtrage par type et date
CREATE INDEX idx_signaux_type_date ON signaux(type, date_publication DESC);
CREATE INDEX idx_signaux_fts ON signaux
  USING gin(to_tsvector('french', titre || ' ' || COALESCE(description, '')));

-- =====================
-- ALERTES VEILLE (abonnements utilisateurs)
-- =====================
CREATE TABLE alertes_veille (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  label TEXT NOT NULL, -- ex: "cobotique + agro"
  mots_cles TEXT[] NOT NULL,
  types_signal signal_type[],
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- =====================
-- MISES EN RELATION
-- =====================
CREATE TABLE mises_en_relation (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_demandeur UUID REFERENCES organisations(id) ON DELETE CASCADE,
  org_destinataire UUID REFERENCES organisations(id) ON DELETE CASCADE,
  contact_demandeur UUID REFERENCES contacts(id),
  message TEXT,
  is_anonyme BOOLEAN DEFAULT FALSE,
  statut relation_status DEFAULT 'en_attente',
  score_matching INTEGER, -- score calculé au moment de la demande
  reponse_message TEXT,
  repondu_at TIMESTAMPTZ,
  expires_at TIMESTAMPTZ DEFAULT (NOW() + INTERVAL '30 days'),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  CONSTRAINT no_self_relation CHECK (org_demandeur != org_destinataire)
);

-- =====================
-- SUGGESTIONS DE MATCHING (précalculées)
-- =====================
CREATE TABLE match_suggestions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  org_id UUID REFERENCES organisations(id) ON DELETE CASCADE,
  org_suggeree UUID REFERENCES organisations(id) ON DELETE CASCADE,
  score INTEGER NOT NULL CHECK (score BETWEEN 0 AND 100),
  raison TEXT, -- explication lisible générée par IA
  score_complementarite INTEGER, -- 0-100, poids 35%
  score_besoin_miroir INTEGER,   -- 0-100, poids 40%
  score_proximite INTEGER,       -- 0-100, poids 25%
  is_dismissed BOOLEAN DEFAULT FALSE,
  computed_at TIMESTAMPTZ DEFAULT NOW(),
  CONSTRAINT no_self_suggest CHECK (org_id != org_suggeree)
);

-- Index pour récupérer rapidement les suggestions d'une orga
CREATE INDEX idx_suggestions_org ON match_suggestions(org_id, score DESC);
```

### 4.3 Données de seed (domaines robotique)

```sql
-- Insérer les domaines de base
INSERT INTO domaines (label, niveau) VALUES
  -- Niveau 1 : secteurs
  ('Robotique industrielle', 1),
  ('Cobotique', 1),
  ('Robotique médicale', 1),
  ('Robotique de service', 1),
  ('Drones professionnels', 1),
  ('Robotique spatiale', 1),
  ('Robotique agricole', 1),
  ('Robotique de défense', 1),
  ('Robotique logistique', 1),
  -- Niveau 2 : technologies
  ('Vision industrielle', 2),
  ('Manipulation et préhension', 2),
  ('Navigation autonome', 2),
  ('IA embarquée', 2),
  ('Simulation robotique', 2),
  ('Actionneurs et mécatronique', 2),
  ('Interfaces homme-robot', 2),
  ('Planification de trajectoire', 2),
  -- Niveau 3 : applications
  ('Soudage robotisé', 3),
  ('Palettisation', 3),
  ('Inspection automatisée', 3),
  ('Chirurgie assistée', 3),
  ('Rééducation', 3);

-- Insérer les clusters fondateurs
INSERT INTO clusters (nom, region, site_web) VALUES
  ('Coboteam', 'Auvergne-Rhône-Alpes', 'https://coboteam.fr'),
  ('Robotics Place', 'Occitanie', 'https://robotics-place.com'),
  ('Proxinnov', 'Pays de la Loire', 'https://proxinnov.fr'),
  ('Réseau 3R', 'France', NULL),
  ('Aquitaine Robotics', 'Nouvelle-Aquitaine', NULL);
```

### 4.4 Fonctions Postgres

```sql
-- Calcul automatique du score de complétude
CREATE OR REPLACE FUNCTION compute_score_completude(org_id UUID)
RETURNS INTEGER AS $$
DECLARE
  score INTEGER := 0;
  org organisations%ROWTYPE;
  has_domaines BOOLEAN;
  has_cluster BOOLEAN;
  has_besoin BOOLEAN;
  has_contact BOOLEAN;
BEGIN
  SELECT * INTO org FROM organisations WHERE id = org_id;

  IF org.nom IS NOT NULL AND org.nom != '' THEN score := score + 15; END IF;
  IF org.description IS NOT NULL AND length(org.description) > 50 THEN score := score + 20; END IF;
  IF org.region IS NOT NULL THEN score := score + 10; END IF;
  IF org.logo_url IS NOT NULL THEN score := score + 10; END IF;
  IF org.site_web IS NOT NULL THEN score := score + 10; END IF;
  IF org.annee_fondation IS NOT NULL THEN score := score + 5; END IF;

  SELECT EXISTS(SELECT 1 FROM org_domaines WHERE org_id = org.id) INTO has_domaines;
  IF has_domaines THEN score := score + 15; END IF;

  SELECT EXISTS(SELECT 1 FROM org_clusters WHERE org_id = org.id) INTO has_cluster;
  IF has_cluster THEN score := score + 5; END IF;

  SELECT EXISTS(SELECT 1 FROM besoins_offres WHERE org_id = org.id AND is_active = TRUE) INTO has_besoin;
  IF has_besoin THEN score := score + 10; END IF;

  RETURN LEAST(score, 100);
END;
$$ LANGUAGE plpgsql;

-- Trigger pour mettre à jour le score automatiquement
CREATE OR REPLACE FUNCTION trigger_update_score()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE organisations
  SET score_completude = compute_score_completude(NEW.id),
      updated_at = NOW()
  WHERE id = NEW.id;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER on_org_update
  AFTER INSERT OR UPDATE ON organisations
  FOR EACH ROW EXECUTE FUNCTION trigger_update_score();

-- Fonction de matching score (sans pgvector pour le POC)
CREATE OR REPLACE FUNCTION compute_match_score(org_a UUID, org_b UUID)
RETURNS INTEGER AS $$
DECLARE
  score_complementarite INTEGER := 0;
  score_besoin_miroir INTEGER := 0;
  score_proximite INTEGER := 0;
  shared_domaines INTEGER;
  has_mirror_need BOOLEAN;
  same_region BOOLEAN;
  same_cluster BOOLEAN;
BEGIN
  -- Score complémentarité (domaines partagés ou complémentaires)
  SELECT COUNT(*) INTO shared_domaines
  FROM org_domaines a
  JOIN org_domaines b ON a.domaine_id = b.domaine_id
  WHERE a.org_id = org_a AND b.org_id = org_b;
  score_complementarite := LEAST(shared_domaines * 20, 100);

  -- Score besoin miroir (offre de A correspond à demande de B ou vice versa)
  SELECT EXISTS(
    SELECT 1 FROM besoins_offres bo_a, besoins_offres bo_b
    WHERE bo_a.org_id = org_a AND bo_b.org_id = org_b
    AND bo_a.is_active = TRUE AND bo_b.is_active = TRUE
    AND (
      (bo_a.type IN ('offre_prestation', 'offre_technologie') AND bo_b.type IN ('cherche_partenaire_rd', 'cherche_expert'))
      OR
      (bo_b.type IN ('offre_prestation', 'offre_technologie') AND bo_a.type IN ('cherche_partenaire_rd', 'cherche_expert'))
    )
  ) INTO has_mirror_need;
  IF has_mirror_need THEN score_besoin_miroir := 80; END IF;

  -- Score proximité (même région ou même cluster)
  SELECT
    (SELECT region FROM organisations WHERE id = org_a) =
    (SELECT region FROM organisations WHERE id = org_b)
  INTO same_region;
  IF same_region THEN score_proximite := 60; END IF;

  SELECT EXISTS(
    SELECT 1 FROM org_clusters a JOIN org_clusters b ON a.cluster_id = b.cluster_id
    WHERE a.org_id = org_a AND b.org_id = org_b
  ) INTO same_cluster;
  IF same_cluster THEN score_proximite := GREATEST(score_proximite, 80); END IF;

  -- Score final pondéré
  RETURN (score_complementarite * 0.35 + score_besoin_miroir * 0.40 + score_proximite * 0.25)::INTEGER;
END;
$$ LANGUAGE plpgsql;
```

### 4.5 Row Level Security

```sql
-- Organisations : lecture publique, écriture par référent
ALTER TABLE organisations ENABLE ROW LEVEL SECURITY;

CREATE POLICY "organisations_select_all" ON organisations
  FOR SELECT USING (TRUE);

CREATE POLICY "organisations_update_own" ON organisations
  FOR UPDATE USING (
    id IN (
      SELECT org_id FROM contacts
      WHERE user_id = auth.uid() AND is_referent = TRUE
    )
  );

-- Signaux : lecture publique
ALTER TABLE signaux ENABLE ROW LEVEL SECURITY;
CREATE POLICY "signaux_select_all" ON signaux FOR SELECT USING (is_published = TRUE);

-- Mises en relation : visibles uniquement par les orgas concernées
ALTER TABLE mises_en_relation ENABLE ROW LEVEL SECURITY;
CREATE POLICY "relations_select_own" ON mises_en_relation
  FOR SELECT USING (
    org_demandeur IN (SELECT org_id FROM contacts WHERE user_id = auth.uid())
    OR
    org_destinataire IN (SELECT org_id FROM contacts WHERE user_id = auth.uid())
  );

-- Alertes : visibles uniquement par leur propriétaire
ALTER TABLE alertes_veille ENABLE ROW LEVEL SECURITY;
CREATE POLICY "alertes_own" ON alertes_veille
  FOR ALL USING (user_id = auth.uid());
```

---

## 5. Structure du projet Next.js

```
robohub/
├── app/
│   ├── layout.tsx                    # Layout racine (nav globale)
│   ├── page.tsx                      # Homepage (dashboard)
│   ├── (auth)/
│   │   ├── login/page.tsx            # Page de connexion (magic link)
│   │   └── callback/route.ts         # Callback Supabase Auth
│   ├── annuaire/
│   │   ├── page.tsx                  # Liste + recherche + filtres
│   │   └── [slug]/page.tsx           # Fiche organisation
│   ├── veille/
│   │   └── page.tsx                  # Feed de veille + alertes
│   ├── matching/
│   │   └── page.tsx                  # Suggestions de mise en relation
│   ├── mon-profil/
│   │   └── page.tsx                  # Gestion fiche organisation
│   └── api/
│       ├── signaux/seed/route.ts     # Seed de signaux de démo
│       └── matching/compute/route.ts # Calcul des suggestions
├── components/
│   ├── layout/
│   │   ├── Navbar.tsx
│   │   └── Sidebar.tsx
│   ├── annuaire/
│   │   ├── OrgCard.tsx               # Carte organisation (liste)
│   │   ├── OrgProfile.tsx            # Fiche complète
│   │   ├── SearchBar.tsx             # Recherche + filtres
│   │   ├── ScoreRing.tsx             # Anneau SVG score de complétude
│   │   └── DomaineTags.tsx           # Tags de domaines
│   ├── veille/
│   │   ├── SignalCard.tsx            # Carte signal de veille
│   │   ├── AlerteForm.tsx            # Formulaire création alerte
│   │   └── TendancesWidget.tsx       # Widget tendances du mois
│   ├── matching/
│   │   ├── MatchCard.tsx             # Carte suggestion de matching
│   │   └── RelationModal.tsx         # Modal envoi demande de contact
│   └── ui/                           # Composants shadcn/ui (auto-générés)
├── lib/
│   ├── supabase/
│   │   ├── client.ts                 # Client Supabase (browser)
│   │   ├── server.ts                 # Client Supabase (server)
│   │   └── types.ts                  # Types générés depuis le schéma
│   ├── utils.ts                      # Helpers génériques
│   └── matching.ts                   # Logique de scoring côté client
├── hooks/
│   ├── useOrganisations.ts
│   ├── useSignaux.ts
│   └── useMatching.ts
├── supabase/
│   └── migrations/
│       ├── 001_initial_schema.sql
│       ├── 002_seed_domaines.sql
│       └── 003_seed_demo_data.sql
└── public/
    └── assets/
```

---

## 6. Spécification des pages — Module par module

### 6.1 Homepage (`/`)

**Layout** : 2 colonnes (ratio 1.6:1), nav en haut.

**Colonne principale** :
1. Hero stats (4 métriques : nb orgas, clusters, signaux cette semaine, AAP ouverts)
2. Barre de recherche globale (nom, ville, domaine)
3. Feed "Acteurs à découvrir" — 4 cartes org avec avatar initiales, type, domaines principaux

**Colonne latérale** :
1. Prochains événements (3 items, date-box colorée)
2. Tendances du mois (4 keywords avec barre de progression et % variation)
3. AAP ouverts (3 items avec date de clôture)

**Comportement** :
- Pas d'auth requise pour lire
- Si connecté : personnaliser les suggestions selon les domaines du profil
- Si non connecté : bouton CTA "Rejoindre RoboHub" visible

---

### 6.2 Annuaire (`/annuaire`)

**Filtres disponibles** :
- Recherche textuelle (nom, description, ville) — full-text Postgres
- Type d'organisation (multi-select)
- Région (select)
- Cluster (select)
- Domaines (multi-select, filtres cascadants)
- Taille (select)
- Score complétude minimum (slider 0-100)

**Liste** : grille de cartes `OrgCard` (3 colonnes desktop, 1 mobile).

**Composant `OrgCard`** :
```tsx
// Props
interface OrgCardProps {
  id: string
  slug: string
  nom: string
  type: OrgType
  region: string
  ville?: string
  description?: string
  domaines: string[]        // labels des 3 premiers domaines
  score_completude: number
  logo_url?: string
  has_active_besoin: boolean
}
```
- Avatar : initiales du nom sur fond coloré (couleur déterminée par hash du nom)
- Badge type (startup=violet, labo=bleu, PME=teal, etc.)
- Score de complétude visible comme petit indicateur coloré
- Indicateur "Recherche partenaire" si has_active_besoin = true

**Page fiche (`/annuaire/[slug]`)** :
Layout 2 colonnes :
- Gauche : description, domaines, collaborations actives (requête sur mises_en_relation acceptées)
- Droite : infos clés (tableau), besoins/offres actifs, signaux d'activité récents, boutons CTA

**Boutons CTA** :
1. "Demander une introduction" → ouvre RelationModal
2. "Proposer une collaboration" → même modal, type différent
3. "Suivre cet acteur" → ajoute à une liste de suivi (table `suivis` simple)

---

### 6.3 Veille (`/veille`)

**Layout** : 2 colonnes (ratio 1.8:1).

**Colonne principale — Feed** :
- Filtres pills horizontaux : Tous | Brevets | Publications | Financements | Emploi | Événements | Levées de fonds
- Liste de `SignalCard` triés par date_publication DESC

**Composant `SignalCard`** :
```tsx
interface SignalCardProps {
  id: string
  type: SignalType
  titre: string
  description?: string
  source_nom: string
  date_publication: string
  score_pertinence: number  // affiché si > 70
  domaines_tags: string[]
  orgs_mentionnees: OrgMini[]  // nom + slug des orgs détectées
}
```
- Badge type coloré (brevet=vert, publication=bleu, financement=violet, levée=orange)
- Score de pertinence affiché comme badge "Pertinence XX%"
- Section "Pertinent pour :" avec chips des orgs mentionnées (cliquables → fiche orga)

**Colonne latérale** :
1. Mes alertes actives (liste avec dot coloré + nb hits semaine)
2. Formulaire "Créer une alerte" (mots-clés + types de signaux)
3. Tendances 30 jours (keywords + barre + %)
4. Stats de la semaine (4 métriques : brevets FR, publications arXiv, AAP, levées)

**Auth requise** pour les alertes. Section lecture accessible à tous.

---

### 6.4 Matching (`/matching`)

**Auth requise** — rediriger vers `/login` si non connecté.

**Layout** : 2 colonnes (ratio 1.7:1).

**Colonne principale — Suggestions** :
- Header : "Suggestions pour [Nom Orga]" + sous-titre explicatif
- Première carte : badge "Meilleure correspondance" + border accentuée
- Liste de `MatchCard`

**Composant `MatchCard`** :
```tsx
interface MatchCardProps {
  org_suggeree: OrgMini
  score: number               // 0-100
  raison: string             // explication lisible
  score_complementarite: number
  score_besoin_miroir: number
  score_proximite: number
  domaines_communs: string[]
}
```
- Score affiché comme badge (>85: violet, 70-85: gris, <70: transparent)
- Raison affichée dans un encadré gris avec prefix "Pourquoi ce match :"
- 3 boutons : "Demander une introduction" | "Voir la fiche" | "Ignorer"
- "Ignorer" déclenche `UPDATE match_suggestions SET is_dismissed = TRUE`

**Colonne latérale — Mes relations** :
- Liste des mises_en_relation où l'orga est demandeur ou destinataire
- Statut coloré (acceptée=vert, en_attente=orange, déclinée=gris)
- Si destinataire + statut en_attente : boutons "Accepter" / "Décliner"

**Modal `RelationModal`** :
```tsx
// Champs
message: string         // textarea optionnelle
attach_fiche: boolean   // checkbox, défaut true
is_anonyme: boolean     // checkbox, défaut false
```
- Si `is_anonyme` : la fiche n'est pas jointe, le nom est masqué jusqu'à acceptation
- Submit → INSERT dans mises_en_relation

---

### 6.5 Mon profil (`/mon-profil`)

**Auth requise**.

**Layout** : 2 colonnes (ratio 1.8:1).

**Colonne principale — Formulaire** :
Section "Identité" : nom, type, région, ville, taille, année fondation, description (textarea, max 300 car.)
Section "Domaines de compétence" : grille de pills cliquables (toggle on/off), données depuis table `domaines`
Section "Besoins et offres" : liste existante + formulaire ajout inline (type, titre, expires_at)
Section "Liens" : site_web, linkedin_url
Bouton "Enregistrer" → UPSERT sur organisations + org_domaines

**Colonne latérale** :
1. Score de complétude : SVG anneau + checklist 8 critères avec ✓/! 
2. Signaux d'activité détectés : liste des 3 derniers signaux automatiques
3. Statistiques de visibilité : vues ce mois, contacts reçus, suggestions matching

---

## 7. Données de démonstration

Seed avec 20 organisations fictives couvrant les différents types, régions et domaines. Voir ci-dessous les 5 premières comme modèle :

```sql
-- 003_seed_demo_data.sql
INSERT INTO organisations (slug, nom, type, description, region, ville, taille, annee_fondation, score_completude) VALUES
(
  'syrobo-systemes',
  'Syrobo Systèmes',
  'integrateur',
  'Intégrateur spécialisé dans le déploiement de cobots et systèmes de vision en milieu industriel. Références dans l''agroalimentaire, la plasturgie et la métallurgie. Partenaire certifié Universal Robots et FANUC.',
  'Auvergne-Rhône-Alpes', 'Grenoble', '10_50', 2009, 70
),
(
  'exomed-technologies',
  'ExoMed Technologies',
  'startup',
  'Startup deeptech développant un robot d''assistance chirurgicale pour la chirurgie mini-invasive. Levée de fonds Série A de 12M€ en 2026.',
  'Île-de-France', 'Paris', '10_50', 2020, 85
),
(
  'lirmm-dexter',
  'LIRMM — Équipe DEXTER',
  'laboratoire',
  'Équipe de recherche spécialisée en manipulation robotique et apprentissage pour la préhension en environnements non structurés. CNRS / Université de Montpellier.',
  'Occitanie', 'Montpellier', '10_50', 2005, 90
),
(
  'dynadrone-pro',
  'DynaDrone Pro',
  'pme',
  'PME spécialisée dans les drones professionnels pour inspection d''infrastructures et agriculture de précision.',
  'Occitanie', 'Toulouse', '10_50', 2015, 65
),
(
  'proxinnov',
  'Proxinnov',
  'cluster',
  'Plateforme Régionale d''Innovation dédiée à la robotique industrielle. Plateau technique de 2 000 m² avec 15 robots industriels disponibles pour tests et démonstrations.',
  'Pays de la Loire', 'Saint-Nazaire', '1_10', 2013, 95
);

-- Signaux de démonstration
INSERT INTO signaux (type, titre, description, source_nom, date_publication, score_pertinence, domaines_tags) VALUES
(
  'financement',
  'AMI "Robotique et Machine Intelligente" — ouverture des candidatures',
  'Bpifrance lance un appel à manifestation d''intérêt pour des projets de R&D sur la robotique autonome et l''IA native. Budget total non communiqué. Projets collaboratifs prioritaires.',
  'Bpifrance', NOW() - INTERVAL '2 days', 94,
  ARRAY['Robotique industrielle', 'IA embarquée', 'Cobotique']
),
(
  'brevet',
  'FR3148921 — Système de préhension adaptative par apprentissage par renforcement',
  'Brevet déposé à l''INPI pour un système de préhension adaptant sa stratégie en temps réel via apprentissage par renforcement sur environnements non structurés.',
  'INPI', NOW() - INTERVAL '6 days', 87,
  ARRAY['Manipulation et préhension', 'IA embarquée']
),
(
  'publication',
  'Whole-body control for bipedal locomotion on compliant terrain using MPC',
  'Publication arXiv sur le contrôle du corps complet pour la locomotion bipède sur terrains déformables. Auteurs : INRIA Grenoble, LAAS-CNRS.',
  'arXiv', NOW() - INTERVAL '8 days', 82,
  ARRAY['Navigation autonome', 'Simulation robotique']
),
(
  'levee_fonds',
  'ExoMed Technologies lève 12 M€ en Série A',
  'La startup parisienne ExoMed Technologies annonce une levée de fonds de 12 millions d''euros en Série A auprès de Supernova Invest et Bpifrance Investissement.',
  'Les Échos Start', NOW() - INTERVAL '10 days', 78,
  ARRAY['Robotique médicale', 'Chirurgie assistée']
),
(
  'evenement',
  'Global Industrie Lyon 2026 — Pavillon Robotique',
  'Le salon Global Industrie revient à Eurexpo Lyon. Plus de 2 000 exposants attendus. Le pavillon Robotique & Cobotique est organisé avec le soutien de Coboteam.',
  'GL Events', NOW() + INTERVAL '29 days', 88,
  ARRAY['Robotique industrielle', 'Cobotique']
);
```

---

## 8. Charte graphique et design

### Couleurs principales
```css
/* Primaire — violet RoboHub */
--robohub-primary: #534AB7;
--robohub-primary-light: #EEEDFE;
--robohub-primary-dark: #3C3489;

/* Accents par type */
--color-startup: #534AB7;      /* violet */
--color-labo: #185FA5;         /* bleu */
--color-integrateur: #0F6E56;  /* teal */
--color-pme: #854F0B;          /* amber */
--color-cluster: #3B6D11;      /* green */
--color-grand-groupe: #A32D2D; /* red discret */
```

### Typographie
- Font : Inter ou Geist (Next.js default)
- Weights : 400 (body), 500 (headings, labels)
- Sizes : 12px (meta/labels), 13px (body compact), 14px (body normal), 16px (titres section), 20px (page title)

### Composants de base
- **Cartes** : `border: 1px solid #e5e4dd; border-radius: 10px; padding: 14px 16px; background: #fff;`
- **Badges type orga** : pill coloré, 11px, padding 3px 9px, border-radius 20px
- **Score ring** : SVG `<circle>` avec stroke-dasharray calculé depuis le score
- **Avatars orga** : carré 40px, border-radius 8px, initiales 2 lettres, couleur déterminée par `hash(nom) % 6`

### Couleurs d'avatar (6 palettes en rotation)
```ts
const AVATAR_PALETTES = [
  { bg: '#EEEDFE', color: '#534AB7' },
  { bg: '#E1F5EE', color: '#0F6E56' },
  { bg: '#E6F1FB', color: '#185FA5' },
  { bg: '#FAEEDA', color: '#854F0B' },
  { bg: '#FAECE7', color: '#993C1D' },
  { bg: '#EAF3DE', color: '#3B6D11' },
]
// Usage : AVATAR_PALETTES[hashName(nom) % 6]
```

---

## 9. Système d'engagement — mécaniques à implémenter

### 9.1 Score de complétude (Annuaire)
- Calculé en temps réel par la fonction Postgres `compute_score_completude()`
- Affiché comme SVG ring sur la fiche et dans Mon Profil
- Checklist 8 critères avec ✓ / ! selon l'état
- **Déblocage progressif** : le matching n'est activé qu'à partir de 60% de complétude

### 9.2 Score d'expertise (Réputation)
Incrémenté automatiquement :
- +5 pts : compléter sa fiche à 100%
- +3 pts : publier un besoin/offre
- +10 pts : mise en relation acceptée (les deux parties)
- +5 pts : signal de veille détecté automatiquement (preuve d'activité externe)

### 9.3 Pertinence du feed (Veille)
- Le `score_pertinence` d'un signal est calculé à l'ingestion (pour le POC : valeur mockée entre 60-99)
- Les signaux avec score > 70 affichent le badge "Pertinence XX%"
- Le feed d'un utilisateur authentifié est filtré/trié selon les domaines de son organisation

### 9.4 Raison du matching lisible
- La colonne `raison` dans `match_suggestions` contient une explication en français
- Pour le POC : générer ces raisons via un template simple basé sur les scores :
  ```ts
  function generateRaison(match: MatchSuggestion, orgA: Org, orgB: Org): string {
    if (match.score_besoin_miroir > 60) {
      return `${orgB.nom} ${getBesoinLabel(orgB)} et vous ${getOffreLabel(orgA)}. Complémentarité directe identifiée.`
    }
    if (match.score_complementarite > 60) {
      return `Domaines communs : ${match.domaines_communs.join(', ')}. Synergie technique probable.`
    }
    return `Même cluster régional (${orgA.region}) et profils complémentaires.`
  }
  ```

---

## 10. Pages et routes — récapitulatif

| Route | Auth | Description |
|-------|------|-------------|
| `/` | Non | Homepage avec stats, feed acteurs, tendances |
| `/annuaire` | Non | Liste + filtres de toutes les organisations |
| `/annuaire/[slug]` | Non | Fiche détaillée d'une organisation |
| `/veille` | Non | Feed de signaux, filtrable par type |
| `/veille` (alertes) | Oui | Gérer ses alertes de veille |
| `/matching` | Oui | Suggestions de matching personnalisées |
| `/mon-profil` | Oui | Éditer la fiche de son organisation |
| `/login` | Non | Page connexion magic link |
| `/api/signaux/seed` | Admin | Endpoint pour injecter des signaux de démo |
| `/api/matching/compute` | Admin | Recalculer les suggestions de matching |

---

## 11. Priorités de développement pour le POC

### Phase 1 — Fondations (faire en premier)
1. Setup Next.js + Supabase + Tailwind + shadcn/ui
2. Migrations SQL (schéma complet + seed domaines + seed clusters)
3. Auth magic link fonctionnelle
4. Composants de base : `OrgCard`, `ScoreRing`, `DomaineTags`, `SignalCard`

### Phase 2 — Module Annuaire
5. Page `/annuaire` avec liste, recherche full-text et filtres
6. Page `/annuaire/[slug]` fiche complète
7. Page `/mon-profil` avec formulaire d'édition
8. Score de complétude calculé en temps réel

### Phase 3 — Module Veille
9. Seed de 15-20 signaux de démonstration
10. Page `/veille` avec feed filtrable
11. Formulaire création d'alerte (stockage uniquement, pas d'envoi email pour le POC)

### Phase 4 — Module Matching
12. Calcul des suggestions via la fonction `compute_match_score()`
13. Page `/matching` avec suggestions et raisons
14. Modal `RelationModal` et gestion du statut des mises en relation

### Phase 5 — Homepage et polish
15. Page d'accueil avec tous les widgets
16. Navigation responsive
17. États vides soignés (zero-state si aucune donnée)

---

## 12. Points d'attention pour Claude Code

### À faire impérativement
- Utiliser le **App Router** de Next.js 14, pas Pages Router
- Distinguer **Server Components** (fetch Supabase côté serveur) et **Client Components** (interactivité)
- Toutes les requêtes Supabase côté serveur utilisent `createServerClient` de `@supabase/ssr`
- Toutes les requêtes côté client utilisent `createBrowserClient`
- Les **mutations** (INSERT, UPDATE) passent par des **Server Actions** Next.js (pas d'API Routes sauf les endpoints admin)
- Le schéma SQL complet est dans `/supabase/migrations/` — ne pas créer les tables manuellement via l'UI Supabase

### À éviter
- Pas de `useEffect` pour fetcher des données — utiliser les Server Components
- Pas de `any` TypeScript — générer les types depuis Supabase avec `supabase gen types`
- Pas de style inline sauf cas exceptionnels — utiliser Tailwind
- Ne pas mettre de logique métier dans les composants UI — la déplacer dans `/lib/`

### Qualité du code
- Chaque composant dans son propre fichier
- Noms de fichiers en PascalCase pour les composants, camelCase pour les utilitaires
- Commenter les fonctions Postgres et les logiques de scoring

---

## 13. Commandes de démarrage

```bash
# Créer le projet
npx create-next-app@latest robohub --typescript --tailwind --app --src-dir=false

# Installer les dépendances
cd robohub
npm install @supabase/supabase-js @supabase/ssr
npx shadcn-ui@latest init
npx shadcn-ui@latest add button card input label select badge dialog textarea separator

# Lucide icons (déjà inclus avec shadcn)
npm install lucide-react

# Supabase CLI (pour les migrations)
npm install -D supabase

# Démarrer en développement
npm run dev
```

```bash
# Initialiser Supabase localement (optionnel pour le POC cloud)
npx supabase init
npx supabase link --project-ref [PROJECT_REF]
npx supabase db push  # pousse les migrations
```

---

## 14. Résumé exécutif pour validation

**RoboHub France** est conçu comme le **GitHub de la filière robotique française** : une infrastructure numérique sectorielle qui génère de l'engagement par sa valeur utilitaire, pas par ses features sociales.

Les 3 modules du POC couvrent le cycle complet de valeur :
1. **Annuaire** → être trouvé et trouver (valeur immédiate, zéro friction)
2. **Veille** → revenir régulièrement (raison quotidienne de visiter)
3. **Matching** → générer de la valeur économique concrète (ce qui justifie la cotisation)

Les mécaniques d'engagement s'inspirent de Stack Overflow (réputation), Duolingo (boucle quotidienne + score visible), Strava (compétition micro-locale), et Hugging Face (hub de référence qui génère de l'indexation naturelle).

**L'insight clé** : une plateforme B2B sectorielle qui réussit humanise les organisations (un référent nommé, un score visible, une trajectoire dans le temps) et crée des micro-compétitions locales (top acteurs par cluster/région) plutôt que des classements nationaux inaccessibles.
```

---

*Document généré le 20 mars 2026 — Version 1.0 pour POC Claude Code*
*Prochaine étape : `claude robohub.md` dans le répertoire du projet*
