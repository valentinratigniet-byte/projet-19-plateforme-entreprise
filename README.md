# Projet 19 — Plateforme data d'entreprise multi-domaines

[![CI](https://github.com/valentinratigniet-byte/projet-19-plateforme-entreprise/actions/workflows/ci.yml/badge.svg)](https://github.com/valentinratigniet-byte/projet-19-plateforme-entreprise/actions/workflows/ci.yml)

> **✅ Terminé** : 5 domaines (Ventes, Finance, Marketing, Support Client sur MongoDB, Inventaire/Stock sur
> Firebird), entrepôt en constellation, RLS multi-rôles, DAG dbt sous Airflow, 8 rapports Power BI, CI verte.
> Seule une extension optionnelle (Phase 8, agent IA) n'est pas réalisée. Cadrage d'origine (architecture,
> doctrine, phasage) : issue [#2](https://github.com/valentinratigniet-byte/valentinratigniet-byte/issues/2).
> Ce README ne documente que ce qui est **construit et vérifié**.

## 🎯 Problème métier

Cinq bases "de production" simulées mais délibérément hétérogènes et mal
fichues — les 3 du cadrage initial (Ventes/Commerce, Finance/Compta,
Marketing/Activité), puis étendues le 2026-09-10 à Support Client
(MongoDB, 1re source document store du projet) et Inventaire/Stock
(Firebird, SGBD embarqué de type scanner d'entrepôt) — chacune vivante
via un simulateur d'usage sur plusieurs mois simulés, pour que le
volume et les vrais problèmes (bloat, index inutilisés, doublons)
émergent de l'usage plutôt que d'être injectés à la main. L'objectif :
les rendre exploitables — nettoyage, ETL/ELT, entrepôt en modèle
**constellation** (dimensions partagées, plusieurs faits), RLS
multi-rôles réelle, documentation vivante, connectique de visualisation
multiple, et un volet **housekeeping** (index/bloat) intégré nativement,
pas en périphérie.

**Ambition assumée** : le plus gros projet solo du portfolio à ce jour,
comparable en ampleur à la
[data platform contrôle de gestion](https://github.com/valentinratigniet-byte/data-platform-controle-gestion) — voir l'issue de cadrage pour le détail.

## 🧭 Méthodologie : la démarche, étape par étape

**1. Laisser les défauts émerger de l'usage.** Chaque base source est alimentée par un simulateur qui la fait
vivre sur plusieurs mois : les doublons, les index inutiles, le bloat ou le stock négatif apparaissent comme en
production, au lieu d'être posés à la main là où on sait déjà qu'on les cherchera.

**2. Un domaine à la fois, de bout en bout.** Source → ingestion → staging → fait → RLS → documentation, validé
avant de lancer le domaine suivant. Jamais plusieurs chantiers à moitié faits : chaque domaine terminé sert de
gabarit au suivant (même standard pour les 5).

**3. Documenter la décision avant le code.** Chaque domaine a son état « avant » mesuré, ses décisions, ses règles
de transformation et son état « après » (`domaines/*/avant.md`, `decisions.md`, `regles-transformation.md`,
`apres.md`). On peut relire pourquoi une règle existe, pas seulement ce qu'elle fait.

**4. Ingérer sans jamais abîmer la source.** Lecture seule sur toute source externe, ingestion idempotente (relancée pour
le vérifier), historique des changements conservé par snapshot SCD2, et CDC natif là où la source le permet
(fournisseurs SQL Server). Quand elle ne le permet pas (Firebird), c'est écrit.

**5. Choisir la clé de rapprochement dans les données, pas dans la théorie.** En finance, le numéro de facture
n'est pas partagé entre les sources : le rapprochement facture / écriture se fait par SIREN et montant. Résultat
mesuré : 91 % de rapprochement automatique pour la facture électronique structurée, contre 44 % pour le canal non
structuré.

**6. Prouver la sécurité avec les vrais rôles.** La RLS est posée en `post_hook` dbt (elle survit à chaque
reconstruction), puis vérifiée par `SET ROLE` sur chaque rôle : ce que voit la direction, ce que voit le support,
et ce qu'ils ne doivent pas voir (IBAN masqué par sécurité colonne, aucune donnée personnelle pour la direction).

**7. Rapporter ce qu'on trouve, y compris rien.** L'analyse transverse (campagne → ventes → écart budgétaire) ne
trouve aucune corrélation marketing → ventes, et explique pourquoi : les clients B2B des ventes et les contacts du
CRM n'ont aucune entité commune. C'est une découverte d'architecture, publiée telle quelle plutôt que forcée.

**8. Vérifier un outil avant de croire son résultat.** Le premier audit de housekeeping signalait 182 index
inutilisés sous SQL Server : c'étaient des objets système. Les faux positifs ont été filtrés avant toute
publication.

**Ce que j'ai écarté et pourquoi :** Oracle et ClickHouse comme sources supplémentaires (2 à 8 Go de RAM, trop
lourds pour un VPS partagé), un rafraîchissement automatique de Filiation depuis GitHub Actions (il aurait fallu
exposer l'entrepôt à Internet), et l'agent IA de surveillance (Phase 8) tant que le reste n'était pas solide.

## 🗂️ Architecture

![Schéma d'architecture](docs/architecture.png)

**[Ouvrir le schéma interactif](https://htmlpreview.github.io/?https://github.com/valentinratigniet-byte/projet-19-plateforme-entreprise/blob/main/docs/architecture.html)** (zoom, recherche, suivi des flux, export PNG/SVG). Généré avec [Archify](https://github.com/tt-a1i/archify) depuis [`docs/architecture.archify.json`](docs/architecture.archify.json).

```mermaid
flowchart LR
    subgraph Sources["5 bases sources (simulateurs d'usage)"]
        V["Ventes/Commerce"]
        F["Finance/Compta"]
        M["Marketing/Activité"]
        T["Support Client<br/>(MongoDB)"]
        S["Inventaire/Stock<br/>(Firebird)"]
    end
    Sources --> ETL["ELT (dbt)\nnettoyage + standardisation"]
    ETL --> DWH["Entrepôt — modèle constellation\ndimensions partagées + faits multiples"]
    DWH --> BI["Power BI + Metabase"]
    DWH --> FIL["Filiation (lignage)"]
    HERMES["Hermès Agent\n(Phase 8, optionnelle)"] -.surveille.-> ETL
    HERMES -.surveille.-> DWH
```

Infra réutilisée, pas recréée : VPS + Coolify + n8n déjà en place depuis le
[Projet 18](https://github.com/valentinratigniet-byte/projet-18-monitoring-energie-rte).

**n8n + Apache Airflow — répartition, pas redondance** :
- **n8n** (existant) → orchestration de l'**ingestion** : les 8
  adaptateurs, le mode webhook temps réel du SaaS Marketing. Low-code,
  event-driven. **3 workflows indispensables, certains dès maintenant** —
  1 par domaine, sur la source principale : ingestion AS/400
  (Ventes/Commerce), ingestion SQL Server (Finance/Compta), ingestion
  MySQL (Marketing/Activité). Le reste (sources secondaires, webhook/
  polling SaaS, reverse ETL) attend le besoin réel constaté domaine par
  domaine, pas figé à l'avance.
- **Airflow (nouveau)** → orchestration du **pipeline de transformation** :
  DAG dbt complet (raw → snapshots → staging → marts → tests → slim CI),
  par domaine puis consolidation. Apporte retries fins, sensors, et le
  **backfill** natif que n8n gère mal. Combo dbt+Airflow = le pairing
  d'orchestration le plus reconnu du marché DE. Charge VPS vérifiée
  (2026-09-04) : **2 vCPU, 7.8 Gi RAM (~5 Gi disponibles), 86 Go disque
  libres**, charge actuelle légère (Coolify + n8n + Metabase ≈ 2 Gi
  utilisés) — de la marge pour Airflow, mais les 2 vCPU restent le point
  de vigilance réel une fois plusieurs domaines actifs en parallèle.

<details>
<summary><strong>🔍 Voir le schéma détaillé</strong> — sources précises, adaptateurs, staging par domaine, RLS, reverse ETL</summary>

Un couloir par domaine (source → adaptateur → brut → net), qui converge
vers l'entrepôt, puis un seul bloc d'exploitation en aval — plutôt qu'un
maillage de flèches, pour rester lisible malgré le nombre de briques.
Couleurs = même famille que la charte du portfolio (Petrol & Ambre).
**Hermès Agent (en rouge) fait partie de l'architecture cible mais est en
standby, Phase 8 optionnelle** — les nœuds `HERMES` ci-dessous représentent
ce qui sera branché *si* cette phase se fait, pas ce qui existe dès la
Phase 1.

**Vue simplifiée, un schéma par domaine** (le détail technique complet de
chacun vit dans `domaines/<domaine>/README.md`) :

**🛒 Ventes/Commerce**

```mermaid
flowchart LR
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff

    V1["AS/400 (DB2 for i)<br/>export batch fichier plat"]:::source --> VA["Adaptateur fichier plat"]:::adapter --> VR["raw.ventes (brut)"]:::source --> VS["stg_ventes (net)"]:::staging --> DWH1["Entrepôt constellation"]:::dwh
```

**💶 Finance/Compta**

```mermaid
flowchart LR
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff

    F1["SQL Server"]:::source --> FA1["Adaptateur SQL Server"]:::adapter --> FR["raw.finance (brut)"]:::source
    F2["CSV relevés bancaires"]:::source --> FA2["Adaptateur CSV"]:::adapter --> FR
    FR --> FS["stg_finance (net)"]:::staging --> DWH2["Entrepôt constellation"]:::dwh
```

**📣 Marketing/Activité**

```mermaid
flowchart LR
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff

    M1["MySQL"]:::source --> MA1["Adaptateur MySQL"]:::adapter --> MR["raw.marketing (brut)"]:::source
    M2["Flux JSON événementiel"]:::source --> MA2["Adaptateur JSON"]:::adapter --> MR
    M3a["API SaaS<br/>OAuth2 - webhook + polling"]:::source --> MA3["Adaptateur API REST paginée"]:::adapter --> MR
    MR --> MS["stg_marketing (net)"]:::staging --> DWH3["Entrepôt constellation"]:::dwh
```

**🎫 Support Client** (4ᵉ domaine, ajouté après les 3 premiers — premier
sur un document store, pas une base relationnelle ; détail complet dans
[`domaines/support-client/README.md`](domaines/support-client/README.md))

```mermaid
flowchart LR
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff

    T1["MongoDB<br/>tickets SAV (JSON)"]:::source --> TA["Adaptateur MongoDB"]:::adapter --> TR["raw.support_tickets<br/>(document JSON brut)"]:::source --> TS["stg_support_tickets<br/>(aplati ::jsonb / ->>)"]:::staging --> DWH4["Entrepôt constellation"]:::dwh
```

**📦 Inventaire/Stock** (5ᵉ domaine — SGBD embarqué, pas un document
store ni un ERP classique ; détail complet dans
[`domaines/inventaire-stock/README.md`](domaines/inventaire-stock/README.md))

```mermaid
flowchart LR
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff

    S1["Firebird<br/>articles + mouvements"]:::source --> SA["Adaptateur Firebird"]:::adapter --> SR["raw.stock_articles<br/>raw.stock_mouvements"]:::source --> SS["stg_stock_* <br/>(dédoublonné)"]:::staging --> DWH5["Entrepôt constellation"]:::dwh
```

**Entrepôt → Exploitation → Gouvernance** (commun aux 5 domaines)

```mermaid
flowchart TD
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff
    classDef hermes fill:#D9534F,stroke:#a83a36,color:#ffffff
    classDef doc fill:#e9ecef,stroke:#adb5bd,color:#1a1a1a,stroke-dasharray: 4 3

    DWH["Entrepôt - modèle constellation<br/>dimensions partagées + faits multiples"]:::dwh

    subgraph EXPLOIT["Exploitation"]
        direction TB
        RLS["RLS multi-rôles<br/>RH / Finance / Direction / métier"]:::dwh --> BI["Power BI + Metabase"]:::dwh
        ANALYSE["Analyse transverse<br/>campagne -> ventes -> écart budgétaire"]:::dwh --> BI
        FIL["Filiation (lignage)"]:::dwh
    end

    DWH --> RLS
    DWH --> ANALYSE
    DWH --> FIL
    DWH -- "segment calculé" --> REV["Reverse ETL"]:::adapter -.-> M3["API SaaS Marketing"]:::adapter

    subgraph GOUV["Gouvernance transverse"]
        direction LR
        DOC["decisions.md + regles-transformation.md<br/>par domaine"]:::doc
        HERMES["Hermès Agent"]:::hermes
    end

    DOC -. "documente chaque domaine + l'entrepôt" .-> DWH
    DOC -. "enrichit" .-> FIL
    HERMES -. "surveille fraîcheur/dbt/RLS/bloat" .-> DWH
    HERMES -. "surveille externe quota/panne SaaS" .-> M3
```

<details>
<summary><strong>🖼️ Vue complète, une seule image</strong> — pour présentation (tous les domaines + exploitation + gouvernance ensemble)</summary>

```mermaid
flowchart TD
    classDef source fill:#6c757d,stroke:#495057,color:#ffffff
    classDef adapter fill:#E4A93C,stroke:#b8842a,color:#1a1a1a
    classDef staging fill:#137A8B,stroke:#0d5866,color:#ffffff
    classDef dwh fill:#2FA36B,stroke:#1f7a51,color:#ffffff
    classDef hermes fill:#D9534F,stroke:#a83a36,color:#ffffff
    classDef doc fill:#e9ecef,stroke:#adb5bd,color:#1a1a1a,stroke-dasharray: 4 3

    subgraph DOM_V["🛒 Ventes/Commerce"]
        direction TB
        V1["AS/400 (DB2 for i)\nexport batch fichier plat"]:::source --> VA["Adaptateur fichier plat"]:::adapter --> VR["raw.ventes (brut)"]:::source --> VS["stg_ventes (net)"]:::staging
    end

    subgraph DOM_F["💶 Finance/Compta"]
        direction TB
        F1["SQL Server"]:::source --> FA1["Adaptateur SQL Server"]:::adapter --> FR["raw.finance (brut)"]:::source
        F2["CSV relevés bancaires"]:::source --> FA2["Adaptateur CSV"]:::adapter --> FR
        FR --> FS["stg_finance (net)"]:::staging
    end

    subgraph DOM_M["📣 Marketing/Activité"]
        direction TB
        M1["MySQL"]:::source --> MA1["Adaptateur MySQL"]:::adapter --> MR["raw.marketing (brut)"]:::source
        M2["Flux JSON événementiel"]:::source --> MA2["Adaptateur JSON"]:::adapter --> MR
        M3["API SaaS\nOAuth2 · webhook + polling"]:::source --> MA3["Adaptateur API REST paginée"]:::adapter --> MR
        MR --> MS["stg_marketing (net)"]:::staging
    end

    VS & FS & MS --> DWH["Entrepôt — modèle constellation\ndimensions partagées + faits multiples"]:::dwh

    subgraph EXPLOIT["Exploitation"]
        direction TB
        RLS["RLS multi-rôles\nRH / Finance / Direction / métier"]:::dwh --> BI["Power BI + Metabase"]:::dwh
        ANALYSE["Analyse transverse\ncampagne → ventes → écart budgétaire"]:::dwh --> BI
        FIL["Filiation (lignage)"]:::dwh
    end

    DWH --> RLS
    DWH --> ANALYSE
    DWH --> FIL
    DWH -- "segment calculé" --> REV["Reverse ETL"]:::adapter -.-> M3

    subgraph GOUV["Gouvernance transverse"]
        direction LR
        DOC["decisions.md + regles-transformation.md\npar domaine"]:::doc
        HERMES["Hermès Agent"]:::hermes
    end

    DOC -- "documente chaque domaine + l'entrepôt" --> DOM_V
    DOC -.-> DOM_F
    DOC -.-> DOM_M
    DOC -.-> DWH
    DOC -- "enrichit" --> FIL

    HERMES -- "surveille fraîcheur/dbt/RLS/bloat" --> DOM_V
    HERMES -.-> DOM_F
    HERMES -.-> DOM_M
    HERMES -.-> DWH
    HERMES -- "surveille externe quota/panne SaaS" --> M3

    subgraph LEGEND["🔑 Légende"]
        direction LR
        L1["Source brute"]:::source
        L2["Adaptateur (n8n)"]:::adapter
        L3["Staging net (dbt)"]:::staging
        L4["Entrepôt & Exploitation"]:::dwh
        L5["Hermès Agent"]:::hermes
        L6["Documentation"]:::doc
    end

    DOM_M ~~~ LEGEND
```

</details>

</details>

## 🚀 Phasage (par domaine, pas par couche technique)

1. ✅ Infra partagée (VPS/Coolify existant + Airflow)
2. ✅ Domaine 1 — Ventes/Commerce, bout en bout (source sale → nettoyage → staging → fait → RLS → doc) — **terminé le 2026-09-05**, cf. [`domaines/ventes-commerce/`](domaines/ventes-commerce/)
3. ✅ Domaine 2 — Finance/Compta — **terminé le 2026-09-05**, cf. [`domaines/finance-compta/`](domaines/finance-compta/)
4. ✅ Domaine 3 — Marketing/Activité — **terminé le 2026-09-05**, cf. [`domaines/marketing-activite/`](domaines/marketing-activite/)
5. ✅ Consolidation constellation + dictionnaire global + connectique multi-domaines + **analyse transverse** (`docs/analyse-transverse.md`, livrable obligatoire) — **terminée le 2026-09-05**
6. ✅ Housekeeping transverse (index/bloat sur les 3 sources + l'entrepôt) — **terminée le 2026-09-05**
7. ✅ Filiation branché (scan additif `scan_database.py --merge`, 137 nœuds/7 systèmes) — **terminée le 2026-09-05**
8. **(Optionnelle) Hermès Agent** — en standby, ajoutée seulement si le
   reste du projet est solide et que ça vaut le temps investi. Surveiller
   un pipeline qui n'existe pas encore n'a pas de sens — même schéma que
   le Projet 18, où l'alerting est arrivé après le build initial.
   Architecture déjà tranchée si cette phase se fait : surveillance
   périodique (fraîcheur/RLS/bloat/dépendance SaaS/changements
   structurels) sur un **modèle local** (Ollama — la latence ne compte pas
   pour du monitoring en tâche de fond, VPS limité à 2 vCPU vérifié) +
   réponse aux questions posées en direct sur **API Claude** (coût à
   l'usage réel, quasi nul car ponctuel). Coût de base : 0€.

**Analyse transverse (Phase 5)** — le fil narratif qui a motivé le choix
des 3 domaines dès le départ, rendu explicite plutôt qu'implicite : suit
campagne marketing → impact ventes → écart budgétaire finance, en
réutilisant ouvertement les méthodes déjà prouvées du portfolio —
décomposition Prix/Volume/Mix ([Projet 15](https://github.com/valentinratigniet-byte/projet-15-reporting-ecarts-cg))
et allocation ABC costing ([Projet 17](https://github.com/valentinratigniet-byte/projet-17-rentabilite-produit-client))
appliquées sur les données réellement entreposées ici. Boucle
explicitement DE → BA → CG au lieu de s'arrêter à l'entrepôt.

**Doctrine "tentaculaire mais chirurgical"** (reprise et étendue du Projet 18) :
un seul domaine construit et validé de bout en bout avant de lancer le
suivant — jamais plusieurs chantiers à moitié faits en parallèle.

## 🗃️ Structure du repo

Un seul repo, un gros dossier par domaine (pas 3 repos séparés) — garde un
point d'entrée unique et une chaîne dbt unique pour partager facilement les
dimensions de la constellation entre domaines. Chaque domaine aura sa doc
"avant/après mission" (état brut chiffré → nettoyage → recommandations pour
l'équipe métier concernée), dans l'esprit du
[Projet 02](https://github.com/valentinratigniet-byte/projet-02-pipeline-nettoyage-qualite)
élargi avec une vraie section recommandations.

```
projet-19-plateforme-entreprise/
├── README.md
├── LICENSE
├── domaines/
│   ├── ventes-commerce/      <- README.md, source/, avant.md, decisions.md, regles-transformation.md, apres.md
│   ├── finance-compta/       <- idem
│   ├── marketing-activite/   <- idem
│   ├── support-client/       <- README.md, ingestion.py, rls.sql, test_rls.py, source/ (MongoDB)
│   └── inventaire-stock/     <- README.md, ingestion.py, rls.sql, test_rls.py, source/ (Firebird)
├── dbt/                       <- projet unique, raw -> snapshots (SCD 2) -> staging/{ventes,finance,marketing} -> marts constellation
│                                  + dbt docs (doc technique auto-générée)
├── airflow/                    <- DAG dbt (raw -> snapshots -> staging -> marts -> tests -> slim CI)
├── entrepot/                  <- dictionnaire de données généré, schéma `raw` (brut) + constellation (net)
├── hermes-agent/               <- config/déploiement Hermès Agent (Phase 8, optionnelle)
└── docs/                       <- guide-realisation.md, outils.md, construction-etl-erp-dbt.md, pieges-*.md, housekeeping
```

**Coût — 0€ garanti sur les phases 1 à 7**, 4 décisions explicites pour
que ce soit vérifié, pas supposé :
1. **SQL Server (Docker)** — édition `Developer` forcée (`MSSQL_PID=Developer`),
   pas l'édition Evaluation par défaut qui expire à 180 jours.
2. **API SaaS Marketing** — simulée par un mock maison (0€ garanti) ou
   tier gratuit réel, jamais un plan payant.
3. **Entrepôt Postgres** — auto-hébergé sur le VPS existant via Coolify,
   pas un nouveau projet Supabase séparé.
4. **Comparatif pganalyze** (housekeeping, Phase 6) — sur documentation
   publique, pas un abonnement réel ; pgHero et le script maison, eux,
   sont réellement déployés.

Le VPS lui-même est un coût déjà engagé pour le Projet 18, pas une
dépense nouvelle.

**État du VPS (novembre 2026).** L'entrepôt Postgres, le pipeline dbt
quotidien (Airflow), n8n, Metabase et pgHero tournent chaque jour. Les
4 sources simulées (SQL Server, MySQL, MongoDB, Firebird) sont arrêtées
pour libérer la mémoire du serveur partagé : leurs données sont déjà
chargées dans l'entrepôt et leurs volumes sont conservés, ce qui permet
de les relancer. La CI les redémarre toutes à chaque push et rejoue le
pipeline complet de bout en bout.

**`docs/guide-realisation.md` et `docs/pieges-*.md`** — écrits **au fil de
l'implémentation réelle**, pas rédigés à l'avance : un guide de
reproduction complet du projet étape par étape (infra → domaines →
consolidation → Filiation), et des fichiers pièges (un par grande zone),
même format déjà éprouvé au
[Projet 18](https://github.com/valentinratigniet-byte/projet-18-monitoring-energie-rte)
(`pieges-api-rte.md`, `pieges-infra.md`) : problème réel rencontré → cause
→ solution → ce qu'il faut retenir. Rien d'inventé à l'avance — c'est ce
qui rend le projet transmissible, pas seulement montré.

**Deux couches dans l'entrepôt (bronze/silver-gold)** — une vraie copie
des bases de production, en deux versions :
- **Brute** — schéma `raw` : copie 1:1 de ce que chaque adaptateur
  extrait, sans transformation. C'est sur cette couche que les dbt
  snapshots s'appliquent (capture l'historique brut avant nettoyage —
  pattern dbt standard). Conservée pour l'audit et la rejouabilité.
- **Nette** — staging (nettoyage par domaine) → marts constellation,
  déjà cadrée.

`regles-transformation.md` (nouveau, par domaine) — table de
correspondance **colonne brute → colonne nette → règle appliquée → renvoi
vers `decisions.md`**. Rend visible ce que fait l'ETL entre brut et net
sans avoir à lire le SQL — `decisions.md` explique le *pourquoi*, ce
fichier montre le *quoi exactement a changé*.

**`decisions.md` par domaine — journal des prises de décision, pas qu'un
rapport qualité.** Identifier, compartimenter/sectoriser et **expliquer**
chaque décision prise sur la donnée à chaque étape, format **donnée
concernée → décision → pourquoi → alternative écartée** :

1. **Identification** — inventaire de ce qui existe dans la source avant
   d'extraire (tables/champs, volumétrie, propriétaire métier).
2. **Compartimentation/sectorisation** — rattachement à un domaine,
   classification de sensibilité (nourrit la RLS multi-rôles).
3. **Extraction** — quel adaptateur choisi et pourquoi, limites acceptées.
4. **Traitement** — transformations métier appliquées et leur raison.
5. **Nettoyage** — chaque règle du staging dbt, justifiée et chiffrée.
6. **Entreposage** — choix de modélisation (grain, clés, dimensions
   partagées, historisation).
7. **Exploitation** — quel dashboard/KPI/décision métier la donnée rend
   possible au final.

Pas qu'un markdown enterré : chaque étape est liée aux objets réels
qu'elle concerne, et le journal alimente [Filiation](https://github.com/valentinratigniet-byte/projet-14-filiation)
(branché en dernière phase) — Filiation montre le *chemin* de la donnée,
`decisions.md` montre le *raisonnement* derrière chaque étape de ce chemin.

**Versionning — code et données.** Le code (dbt, adaptateurs, doc) est
versionné dans le repo Git unique, comme le reste. Les données historisées
via **dbt snapshots** (SCD type 2 natif) là où c'est pertinent par domaine
(client qui change de segment, statut de commande qui évolue, budget
révisé...) plutôt qu'un `dbt run` qui écrase l'état précédent — choix
documenté dans `decisions.md`, étape Entreposage.

**Trois couches de documentation, chacune son rôle** :
- **dbt docs** (natif, auto-généré) — le *quoi* technique : modèles,
  colonnes, tests, DAG de lineage dbt. Alimente `entrepot/`.
- **`decisions.md`** — le *pourquoi* métier derrière chaque choix.
- **Filiation** — le *chemin* complet inter-systèmes (au-delà de dbt
  seul), alimenté par les deux précédents, pas un doublon.

**Séquençage et impact d'un changement** : le DAG dbt (déduit
automatiquement des `ref()`/`source()` entre modèles) garantit l'ordre
d'exécution et l'absence de cycle. En CI, `dbt build --select
state:modified+` compare à un état de référence et limite
exécution/tests aux modèles **modifiés + tout ce qui en dépend en aval** —
voir l'impact d'un changement sur l'entrepôt avant de le merger, sans
relancer tout le projet. Hermès Agent étend son rôle à la détection de
**changements structurels** (DAG modifié, modèle cassé, contrat de schéma
rompu) — distinct de la surveillance de fraîcheur qu'il fait déjà.

**Extraction — un adaptateur par type de source, pas par domaine**,
orchestrés par n8n, réutilisés tels quels pour les 2 domaines ajoutés
après le cadrage initial (Support Client, Inventaire/Stock). Chaque
domaine s'appuie sur une **vraie techno d'entreprise**, pas un mock
Postgres déguisé (pas 5× la même base) :

| Domaine | Techno principale | Pourquoi | Sources secondaires |
|---|---|---|---|
| Ventes/Commerce | **AS/400 (DB2 for i)** — simulé en export batch fichier plat, conventions AS/400 authentiques | Très répandu en ERP/gestion commerciale industrie/distribution françaises | **Excel/Sheets manuel** — grille tarifaire/remises tenue à la main par l'équipe commerciale (cellules fusionnées, formules figées, versions parallèles) |
| Finance/Compta | **SQL Server** (Docker `mcr.microsoft.com/mssql/server`) | Techno standard des ERP compta (Sage, Cegid, SAP Business One) | Export CSV relevés bancaires + **Factur-X** — factures fournisseurs, norme française de facturation électronique (EN 16931/UBL/CII, réforme B2B PDP/PPF), avec coexistence transitoire ancien format/Factur-X |
| Marketing/Activité | **MySQL** (Docker `mysql:8`) | Techno standard des stacks web/CRM | **API SaaS** (type Mailchimp/Brevo — pagination, clé API, rate-limit, sync incrémentale) + flux JSON d'événements (tracking) |
| Support Client | **MongoDB** (Docker `mongo:8.2`) — 1re source document store, aucun schéma fixe (dérive réelle client_id/customer_ref) | Seule source non relationnelle du projet, un vrai test de l'architecture raw/staging/marts au-delà des 3 moteurs SQL | — |
| Inventaire/Stock | **Firebird** (Docker `firebirdsql/firebird:5`) — SGBD embarqué, conçu pour tourner sans admin dédié | Réellement déployé sur scanners d'entrepôt/postes de caisse ; hétérogène différemment de MongoDB (relationnel léger, pas un document store) | — |

Pas de vraie connexion DB2/400 live (licence IBM i) — et ce n'est de toute
façon pas comme ça qu'un atelier AS/400 réel partage sa donnée en pratique :
un job batch nocturne dépose un export à largeur fixe, pas une connexion
SQL directe. C'est ce qu'on simule honnêtement, documenté comme hypothèse
assumée (même discipline "mesuré pas inventé" que le reste du portfolio).

**Source SaaS Marketing — poussée au-delà du simple polling API** :

1. **Push ET pull** — webhook temps réel (n8n, trigger natif) pour les
   événements (ouverture, clic, désabonnement) + API de polling pour le
   rattrapage/backfill et la donnée de référence, avec réconciliation des
   trous laissés par un webhook manqué.
2. **OAuth2 avec refresh de token** — plus réaliste qu'une clé API
   statique (comme les vraies SaaS type HubSpot/Salesforce), cycle
   d'expiration + refresh automatique géré par l'adaptateur, échec de
   refresh alerté plutôt qu'un crash muet.
3. **Reverse ETL** — l'entrepôt repousse un segment calculé (ex. issu de
   l'analyse transverse, Phase 5) vers l'outil SaaS pour une action
   concrète (campagne de relance ciblée) — boucle DE → BA → **action
   métier**, pas seulement DE → reporting.
4. **Hermès Agent surveille la dépendance externe** — pas que la fraîcheur
   interne : quota API consommé, panne/latence du SaaS, échec de refresh
   OAuth2 — un vrai sujet de risque fournisseur, notifié comme le reste.

## ✅ Ce qui est réellement construit et vérifié

**Phase 1 (infra) — Airflow.** Stack `LocalExecutor` minimale, déployée
sur le VPS existant, webserver + scheduler healthy, exposée en HTTPS
(certificat Let's Encrypt valide) sur un sous-domaine `sslip.io` dédié
(non republié ici — voir `docs/guide-realisation.md` pour le détail de
la vérification, adresse volontairement générique).
Entrepôt Postgres auto-hébergé, schéma `raw` + rôles à privilège minimal.
**DAG de production réel** (`dbt_pipeline` : seed → snapshot → run → test
→ docs generate, quotidien à 5h) construit et **vérifié en conditions
réelles** — déclenché manuellement via la CLI Airflow, `state: success`
de bout en bout (**24 modèles, 51/51 tests**) — remplace le DAG de
vérification minimal de l'infra initiale.

**Phase 2 (Domaine Ventes/Commerce) — terminée.** Pipeline complet
vérifié : ingestion conteneurisée et idempotente (AS/400 + Excel) → dbt
(snapshot SCD2, staging avec règles de nettoyage réelles, marts
`dim_client`/`fait_ventes`, **14/14 tests**) → RLS multi-rôles
(**8/8 cas vérifiés par `SET ROLE`**, survit aux reruns dbt) → workflow
n8n **importé, publié et exécuté avec succès** dans l'instance réelle.
Doc complète du domaine dans
[`domaines/ventes-commerce/`](domaines/ventes-commerce/)
(`avant.md`/`decisions.md`/`regles-transformation.md`/`apres.md`).

<details>
<summary>📸 Les 10 workflows n8n publiés dans l'instance réelle (3 ingestion + 7 automatisation transverse)</summary>

![n8n — workflows Projet 19 publiés](docs/screenshots/n8n-workflows-actifs.png)

Au-delà des 3 workflows d'ingestion par domaine, 7 workflows
opérationnels transverses (`ops/`, cf. [`ops/README.md`](ops/README.md)) :
housekeeping hebdomadaire, sauvegarde de l'entrepôt, refresh Filiation
automatisé (résout la limite documentée Phase 7), reverse ETL planifié,
vérification RLS post-déploiement (déclenchée par le DAG dbt), alerte
échec DAG, alerte dérive qualité, watcher Factur-X entrant, traitement
demande RGPD — chacun répond à un manque réel identifié après la Phase 7,
pas des workflows spéculatifs. Tous credentialés, publiés, **testés
réellement** (webhooks via un vrai appel HTTP, schedules via exécution
directe du script sous-jacent) — deux bugs trouvés et corrigés en
testant : l'expression n8n lisait le mauvais chemin dans le payload
webhook (`$json.body.x`, pas `$json.x`), et n8n exige de désactiver puis
réactiver un workflow pour qu'un webhook déjà publié reprenne en compte
un nœud modifié.

</details>

**Phase 3 (Domaine Finance/Compta) — terminée.** SQL Server (édition
Developer) + CSV bancaire + Factur-X (2 canaux), rapprochement
facture/écriture par SIREN+montant (pas par numéro, non partagé entre
sources) → **91 % de rapprochement automatique côté Factur-X structuré,
contre 44 % pour le canal non structuré** — argument chiffré pour la
migration e-facturation. dbt **26/26 tests**, RLS + **sécurité colonne**
sur l'IBAN (nouveauté) **8/8 cas vérifiés**. Doc complète dans
[`domaines/finance-compta/`](domaines/finance-compta/).

**Phase 4 (Domaine Marketing/Activité) — terminée, le plus riche des 3.**
MySQL + JSON événementiel + **mock d'API SaaS avec 4 mécanismes vérifiés
réellement** : OAuth2 (refresh de jeton attendu en conditions réelles),
polling paginé, **webhook push** (réception confirmée côté destinataire),
**reverse ETL** (segment de 124 contacts engagés calculé dans l'entrepôt
et confirmé reçu côté SaaS). RLS avec **minimisation d'accès** —
`role_direction` n'a aucun accès aux données personnelles, seulement à
l'agrégat `fait_performance_campagnes` (8/8 campagnes cohérentes entre
SaaS et MySQL, vérifié). dbt **45/45 tests** (projet entier), RLS
**9/9 cas vérifiés**. Doc complète dans
[`domaines/marketing-activite/`](domaines/marketing-activite/).

**Phase 5 (consolidation + analyse transverse) — terminée.** Modèle
**constellation réel** : `marts.dim_date` partagée entre les 3 domaines.
[`docs/analyse-transverse.md`](docs/analyse-transverse.md) — le livrable
obligatoire du cadrage — applique l'écart Prix/Volume (méthode Projet 15)
sur les vraies données Ventes, **puis rapporte honnêtement l'absence de
corrélation marketing → ventes** : aucun signal trouvé, et surtout
**pourquoi** — Ventes (clients AS/400 B2B) et Marketing (contacts CRM)
n'ont aucune entité commune dans ce modèle, une vraie découverte
d'architecture plutôt qu'une conclusion forcée. Dictionnaire global
généré via `dbt docs generate` (vérifié). dbt **51/51 tests** sur le
projet entier.

<details>
<summary>📸 Graphe de lineage dbt réel (constellation, 24 modèles — capture prise à ce stade, 3 domaines)</summary>

![dbt docs — graphe de lineage complet](docs/screenshots/dbtdocs-lineage.png)

Capture non republiée depuis l'extension à 5 domaines (2026-09-10) — le
projet compte désormais 30 modèles, cf. plus bas.

</details>

**Phase 6 (housekeeping transverse) — terminée.** Script maison
(index inutilisés + bloat) sur les **3 vraies bases** du projet
(Postgres, SQL Server, MySQL — l'AS/400 simulé n'a pas de base à
auditer) + **pgHero réellement déployé et vérifié** (liste les vraies
tables du projet). **2 bugs de faux positifs corrigés avant de publier un
résultat** : 182 "index inutilisés" SQL Server qui étaient en fait des
objets système internes, et des clés primaires Postgres à tort
signalées "à supprimer". [`docs/housekeeping/comparatif.md`](docs/housekeeping/comparatif.md) —
constat : aucun outil du marché (pganalyze, pgHero) ne couvre à lui seul
les 3 technologies réellement utilisées dans ce projet.

<details>
<summary>📸 pgHero réellement déployé (vraies tables du projet)</summary>

![pgHero — Space, vraies tables du projet](docs/screenshots/pghero-space.png)

</details>

**Phase 7 (Filiation branché) — terminée.** Intégration additive dans
[projet-14-filiation](https://github.com/valentinratigniet-byte/projet-14-filiation)
via `scan_database.py --merge` (jamais `extract_filiation.py --target`,
destructif — leçon du Projet 18) sur l'entrepôt réel, schémas
`raw`/`staging`/`marts` : **38 tables/vues scannées, 137 nœuds réels au
total dans l'outil** (7 systèmes désormais suivis). Connexion à
l'entrepôt via tunnel SSH éphémère (le port Postgres n'est exposé qu'en
`127.0.0.1` sur le VPS, jamais sur Internet) — cohérent avec la doctrine
d'accès minimal du projet. **Pas de refresh quotidien automatisé ici**
(contrairement au Projet 18/Supabase, accessible publiquement) : exposer
l'entrepôt à Internet pour qu'un runner GitHub Actions puisse le
scanner contredirait la doctrine RLS/accès minimal appliquée partout
ailleurs dans ce projet — un choix de sécurité assumé, pas un oubli.

**Extension à 2 domaines supplémentaires (2026-09-10) — terminée.**
Recherche de vraies bases de production hétérogènes, trouvables et
pertinentes pour un usage ETL/dbt, auto-hébergeables sur le VPS sans
risque de ressources : 4 candidats évalués (MongoDB, Firebird, Oracle,
ClickHouse), scope resserré à 2 — Oracle et ClickHouse écartés pour leur
empreinte RAM (2-8 Go) trop lourde sur un VPS déjà partagé.
- **Support Client (MongoDB)** — 1re source document store du projet,
  aucun schéma fixe : dérive réelle simulée entre tickets anciens
  (`customer_ref`) et récents (`client_id`), résolue par `coalesce` en
  staging dbt (pas d'adaptateur dbt-mongodb officiel — l'aplatissement
  JSON `::jsonb`/`->>` se fait après l'ingestion, pas avant). RLS
  `role_support`/`role_direction`, **5/5 cas vérifiés**. Détail dans
  [`domaines/support-client/`](domaines/support-client/).
- **Inventaire/Stock (Firebird)** — SGBD embarqué réellement déployé sur
  scanners d'entrepôt/postes de caisse (conçu pour tourner sans
  administrateur dédié) : `TIMESTAMP` sans fuseau, ~50 % des articles en
  stock négatif (aucune validation temps réel côté scanner), doublons de
  double-scan mesurés (105/7807 mouvements). RLS
  `role_stock`/`role_direction`, **11/11 tests dbt**. 3 vrais bugs
  trouvés et corrigés via la CI réelle (healthcheck cassé, conflit de
  dépendances `firebird-driver`/`dbt-core` qui rétrogradait dbt en
  silence, Faker non seedé). Détail dans
  [`domaines/inventaire-stock/`](domaines/inventaire-stock/).

**État courant, remesuré le 2026-09-16** (entrepôt local entièrement
rechargé, 5 domaines réingérés, `dbt seed/snapshot/run/test/docs
generate` réellement rejoués avec la version exacte documentée —
dbt-core 1.12.0 + dbt-postgres 1.11.0) : **30 modèles** (15 staging +
15 marts), **69 data tests + 3 tests unitaires, 72/72 passent**. Ces
chiffres remplacent le "24 modèles / 51 tests" cité plus haut dans les
phases 1 et 5 — celles-ci restent inchangées comme journal du projet à
3 domaines, l'état global à jour vit dans
[`docs/bilan-projet.md`](docs/bilan-projet.md).

Les deux domaines suivent le même standard que les 3 premiers : source
conteneurisée et plafonnée en RAM, simulateur avec défauts réels,
adaptateur Python, dbt staging/marts, rôle RLS dédié vérifié par
`SET ROLE` réel, workflow n8n, CI. La porte événementielle Airflow
(`attendre_tous_les_domaines`) est étendue aux 5 domaines.

**Les 5 domaines, la consolidation, le housekeeping et Filiation sont
maintenant terminés.** Détail complet de la construction, y compris
tous les bugs rencontrés et corrigés (idempotence, RLS qui disparaît à
chaque `dbt run`, casse des identifiants, événements non corrélés entre
simulateurs, `GRANT` table qui neutralise un `REVOKE` colonne, mojibake
MySQL, seed qui visait le mauvais schéma, faux positifs de housekeeping
non filtrés...), dans
[`docs/guide-realisation.md`](docs/guide-realisation.md). Voir
[l'issue #2](https://github.com/valentinratigniet-byte/valentinratigniet-byte/issues/2)
pour le détail complet de chaque brique. Il ne reste que la Phase 8
(optionnelle, Hermès Agent) — en standby.

Cinq lectures complémentaires : [`docs/anatomie-pipeline.md`](docs/anatomie-pipeline.md)
reprend chaque outil du projet de zéro — le concept, un schéma, puis un
cas réel avant/action/après (vrai schéma de table, vraie requête dbt,
vrais chiffres, vraies captures) — pensé comme partie théorique plutôt
que journal de bord ; [`docs/construction-etl-erp-dbt.md`](docs/construction-etl-erp-dbt.md)
reprend ce même guide sous 3 angles transversaux (ETL, ERP, dbt) plutôt
que phase par phase, avec un ordre de construction recommandé si c'était
à refaire ; [`docs/dbt-possibilites-integrations.md`](docs/dbt-possibilites-integrations.md)
prend du recul sur dbt lui-même — en partant de zéro — pour situer ce
projet dans l'écosystème dbt réel : connexions génériques aux progiciels
(ERP/CRM/e-commerce), intégrations (orchestrateurs, CI/CD, BI, IDE,
catalogues tiers) et possibilités au-delà de ce projet (macros, packages,
seeds, environnements, portabilité multi-entrepôt) ; [`docs/outils.md`](docs/outils.md)
liste chaque outil utilisé — lien officiel, tâche, pourquoi ce choix
plutôt qu'une alternative, comment il est concrètement déclenché — et les
règles transverses qui s'appliquent indépendamment de l'outil (lecture
seule sur toute source externe, idempotence vérifiée en relançant, RLS
posée en `post_hook`...) ; [`docs/pistes-power-bi.md`](docs/pistes-power-bi.md)
liste les rapports Power BI à construire (pas encore fait à ce jour) —
7 rapports proposés, contre quels marts précis, et le point RLS
Postgres → Power BI à trancher avant le premier.

---

*Projet 19 du [Portfolio Data](https://github.com/valentinratigniet-byte). Réutilise l'infra du
[Projet 18](https://github.com/valentinratigniet-byte/projet-18-monitoring-energie-rte). Cadrage :
[issue #2](https://github.com/valentinratigniet-byte/valentinratigniet-byte/issues/2).*
