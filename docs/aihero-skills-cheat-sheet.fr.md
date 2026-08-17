# Cheat sheet AI Hero Skills — Codex + GitHub

> Version documentée : AI Hero Skills v1.2 — vérifiée le 17 août 2026
> Cible : développeur autonome utilisant Codex et GitHub
> Périmètre : de l'idée à une pull request prête à fusionner, sans effectuer le merge

<a id="table-des-matieres"></a>

## Table des matières

- [Cheat sheet AI Hero Skills — Codex + GitHub](#cheat-sheet-ai-hero-skills--codex--github)
  - [Table des matières](#table-des-matières)
  - [Légende de provenance](#légende-de-provenance)
  - [Mémo opérationnel](#mémo-opérationnel)
    - [Installation pour Codex](#installation-pour-codex)
    - [Les sept règles à retenir](#les-sept-règles-à-retenir)
    - [Mini-glossaire du workflow](#mini-glossaire-du-workflow)
    - [Le flux global](#le-flux-global)
    - [Choisir la bonne route](#choisir-la-bonne-route)
    - [Continuer, `/clear`, `/compact`, `/handoff` ou sous-agent ?](#continuer-clear-compact-handoff-ou-sous-agent-)
  - [1. Getting Started — détaillé](#1-getting-started--détaillé)
    - [1.1 `/setup-matt-pocock-skills`](#11-setup-matt-pocock-skills)
    - [1.2 `/ask-matt`](#12-ask-matt)
  - [2. The Main Flow — détaillé](#2-the-main-flow--détaillé)
    - [2.1 `/grill-with-docs`](#21-grill-with-docs)
    - [2.2 `/to-spec`](#22-to-spec)
    - [2.3 `/to-tickets`](#23-to-tickets)
    - [2.4 `/implement`](#24-implement)
    - [2.5 `/code-review`](#25-code-review)
  - [3. Shaping — explorer avant de décider](#3-shaping--explorer-avant-de-décider)
    - [3.1 `/wayfinder`](#31-wayfinder)
    - [3.2 `/prototype`](#32-prototype)
    - [3.3 `/research`](#33-research)
  - [4. Upkeep — garder le système sain](#4-upkeep--garder-le-système-sain)
    - [4.1 `/improve-codebase-architecture`](#41-improve-codebase-architecture)
    - [4.2 `/diagnosing-bugs`](#42-diagnosing-bugs)
    - [4.3 `/resolving-merge-conflicts`](#43-resolving-merge-conflicts)
    - [4.4 `/triage`](#44-triage)
    - [4.5 `/wizard`](#45-wizard)
  - [5. Productivity Skills — workflows humains](#5-productivity-skills--workflows-humains)
    - [5.1 `/grill-me`](#51-grill-me)
    - [5.2 `/handoff`](#52-handoff)
    - [5.3 `/to-questionnaire`](#53-to-questionnaire)
    - [5.4 `/teach`](#54-teach)
    - [5.5 `/wait-what`](#55-wait-what)
    - [5.6 `/writing-for-agents`](#56-writing-for-agents)
  - [6. Reference Skills — vocabulaire et règles partagés](#6-reference-skills--vocabulaire-et-règles-partagés)
    - [6.1 `/codebase-design`](#61-codebase-design)
    - [6.2 `/domain-modeling`](#62-domain-modeling)
    - [6.3 `/grilling`](#63-grilling)
    - [6.4 `/tdd`](#64-tdd)
  - [Recettes copiables par workflow](#recettes-copiables-par-workflow)
    - [Petite feature — une session de build](#petite-feature--une-session-de-build)
    - [Grande feature claire — plusieurs sessions](#grande-feature-claire--plusieurs-sessions)
    - [Effort flou — carte de décisions](#effort-flou--carte-de-décisions)
    - [Bug difficile confirmé](#bug-difficile-confirmé)
    - [Dette d'architecture reliée à un changement](#dette-darchitecture-reliée-à-un-changement)
    - [Reprendre dans une autre session](#reprendre-dans-une-autre-session)
  - [Extension Codex + GitHub : du commit à la PR prête](#extension-codex--github--du-commit-à-la-pr-prête)
    - [1. Confirmer la branche et le périmètre](#1-confirmer-la-branche-et-le-périmètre)
    - [2. Produire des commits cohérents](#2-produire-des-commits-cohérents)
    - [3. Valider localement](#3-valider-localement)
    - [4. Effectuer une review indépendante](#4-effectuer-une-review-indépendante)
    - [5. Pousser et ouvrir la pull request](#5-pousser-et-ouvrir-la-pull-request)
    - [6. Vérifier la CI et traiter les retours](#6-vérifier-la-ci-et-traiter-les-retours)
    - [Définition de « PR prête à fusionner »](#définition-de--pr-prête-à-fusionner-)
  - [Ce que les skills ne font pas automatiquement](#ce-que-les-skills-ne-font-pas-automatiquement)
  - [Anti-patterns rapides](#anti-patterns-rapides)
  - [Checklist de choix en 30 secondes](#checklist-de-choix-en-30-secondes)
  - [Inventaire de contrôle — 6 sections, 25 skills](#inventaire-de-contrôle--6-sections-25-skills)
  - [Maintenance du guide](#maintenance-du-guide)

<a id="legende-provenance"></a>

## Légende de provenance

- **[Officiel]** : comportement décrit par la documentation AI Hero liée.
- **[Synthèse]** : règle recomposée à partir de plusieurs pages officielles.
- **[Recommandation]** : adaptation pratique pour Codex et GitHub.
- **[Alerte]** : limite, tension documentaire, comportement daté ou étape manuelle.

Les noms des skills et commandes restent en anglais pour être copiables. Le reste du guide est en français.

> **[Alerte] Écart de version.** La version actuelle comporte **6 sections et 25 skills**. `The Main Flow` contient désormais cinq skills. `/tdd`, parfois visible comme une étape du Main Flow dans d'anciens contenus, se trouve maintenant dans `Reference Skills` et est invoqué par `/implement`.

<a id="memo-operationnel"></a>

## Mémo opérationnel

<a id="memo-installation"></a>

### Installation pour Codex

**[Officiel]** Le catalogue est compatible avec Codex, Claude Code, Cursor, Amp et Copilot. Depuis le dépôt dans lequel les skills doivent être disponibles :

```bash
npx skills@latest add mattpocock/skills
```

**[Officiel]** La commande installe des fichiers éditables dans le projet. Les mises à jour passent par `npx skills update`. Claude Code dispose également d'un plugin managé, mais ce guide cible l'installation par fichiers utilisable dans Codex. Source : [AI Skills for Real Engineers](https://www.aihero.dev/skills).

**[Recommandation] Starter set.** Commencer par les onze skills qui couvrent l'orientation, le flux principal et ses références :

1. `/setup-matt-pocock-skills`
2. `/ask-matt`
3. `/grill-with-docs`
4. `/to-spec`
5. `/to-tickets`
6. `/implement`
7. `/code-review`
8. `/codebase-design`
9. `/domain-modeling`
10. `/grilling`
11. `/tdd`

Ajouter ensuite `Shaping`, `Upkeep` et `Productivity Skills` au moment où leurs branches deviennent utiles. Installer les dépendances de référence avec le skill qui les invoque : `/grill-with-docs` dépend notamment de `/grilling` et `/domain-modeling`, tandis que `/implement` s'appuie sur `/tdd` et le vocabulaire de `/codebase-design`.

**[Recommandation] Vérification de départ.** Avant le premier workflow :

- le dépôt est ouvert à sa racine dans Codex ;
- `git status` est compris et les changements préexistants sont préservés ;
- `gh auth status` confirme l'accès au bon compte GitHub ;
- le dépôt distant, la branche de base et le tracker cible sont identifiés ;
- les scripts de test, lint, typecheck et build sont connus ;
- les instructions réellement chargées par Codex, généralement `AGENTS.md`, pointent vers la configuration utile.

<a id="memo-regles"></a>

### Les sept règles à retenir

1. **[Officiel] Setup une fois par dépôt.** Les autres skills doivent pouvoir trouver le tracker, les règles de domaine et les labels sans deviner.
2. **[Synthèse] Décider avant de construire.** Une idée floue passe par grilling ou shaping ; `/implement` ne doit pas rouvrir la conception.
3. **[Officiel] Adapter le flux à la taille.** Un travail faisable dans une session saute généralement `/to-spec` et `/to-tickets`.
4. **[Officiel] Découper verticalement.** Chaque ticket doit être une tranche démontrable de bout en bout, pas une couche technique isolée.
5. **[Officiel] Une implémentation par contexte frais.** Pour un grand chantier, exécuter `/implement` séparément sur chaque ticket autosuffisant.
6. **[Alerte] Les skills ne publient pas tout.** Labels, fermeture d'issue, push, PR, traitement des retours et merge peuvent rester manuels.
7. **[Recommandation] Vérifier avant de muter GitHub.** Toute réponse, résolution de thread, fermeture d'issue ou publication doit suivre une autorisation explicite et une relecture de l'état distant.

<a id="memo-glossaire"></a>

### Mini-glossaire du workflow

| Terme conservé  | Sens dans ce guide                                                                                        |
| --------------- | --------------------------------------------------------------------------------------------------------- |
| `seam`          | Surface stable par laquelle un comportement peut être exercé et prouvé par un test.                       |
| `tracer bullet` | Tranche verticale minimale mais démontrable, de l'entrée utilisateur jusqu'au résultat observable.        |
| `frontier`      | Ensemble des décisions ouvertes, non bloquées et actuellement résolubles.                                 |
| `fixed point`   | Référence Git immuable utilisée comme départ d'une review, souvent un SHA ou une branche de base résolue. |
| `branch point`  | Commit commun entre la branche de travail et sa branche de base.                                          |
| `prefactoring`  | Petit refactor effectué avant la feature pour rendre son implémentation plus simple et testable.          |
| `red-green`     | Faire échouer un test pour la bonne raison, puis écrire le minimum de code pour le rendre vert.           |
| `HITL`          | _Human in the loop_ : étape qui attend une décision ou une manipulation humaine.                          |
| `AFK`           | Travail autonome pouvant avancer sans présence humaine immédiate.                                         |

<a id="memo-flux-global"></a>

### Le flux global

```mermaid
flowchart TD
    A["Besoin ou problème"] --> B{"La route est-elle claire ?"}
    B -- "Non, effort multi-session" --> W["/wayfinder"]
    B -- "Oui" --> C{"Décision faisable en une session ?"}
    W --> S["/to-spec"]
    C -- "Petite feature" --> G["/grill-with-docs"]
    C -- "Grande feature" --> G
    C -- "Bug confirmé" --> D["/diagnosing-bugs"]
    G --> E{"Build multi-session ?"}
    E -- "Non" --> I["/implement"]
    E -- "Oui" --> S
    S --> T["/to-tickets"]
    T --> I2["/implement par ticket et contexte frais"]
    D --> I
    I --> R["/code-review indépendante"]
    I2 --> R
    R --> F{"Findings vérifiés et traités ?"}
    F -- "Non" --> I
    F -- "Oui" --> P["Push et pull request"]
    P --> CI{"CI verte et retours traités ?"}
    CI -- "Non" --> I
    CI -- "Oui" --> READY["PR prête à fusionner"]
```

**[Alerte]** Le bloc `Push et pull request` est une extension Codex/GitHub, pas un skill AI Hero. L'approbation humaine et le merge sont hors périmètre de ce guide.

<a id="memo-choisir-route"></a>

### Choisir la bonne route

| Situation                        | Route recommandée                                                                             | Validation humaine clé                               | État final observable                          |
| -------------------------------- | --------------------------------------------------------------------------------------------- | ---------------------------------------------------- | ---------------------------------------------- |
| Petite feature, direction claire | `/grill-with-docs → /implement → /code-review → GitHub`                                       | Termes et limites partagés avant l'implémentation    | PR ciblée, checks verts, review traitée        |
| Grande feature, direction claire | `/grill-with-docs → /to-spec → /to-tickets → /implement` par ticket `→ /code-review → GitHub` | Seams de test, spec puis liste des tickets approuvés | Tickets verticaux livrés et PR prête           |
| Grand effort encore flou         | `/wayfinder → /to-spec → /to-tickets → /implement`                                            | Chaque décision de la frontier est résolue           | Carte vidée, spec décidée, tickets exécutables |
| Bug confirmé                     | Repro rouge `→ /diagnosing-bugs → /implement → /code-review`                                  | Reproduction rouge et hypothèse prouvée              | Test de régression vert et cause corrigée      |
| Dette d'architecture             | `/improve-codebase-architecture → /grill-with-docs → Main Flow`                               | Candidat de refactor choisi                          | Changement devenu plus facile puis livré       |
| Question de design non verbale   | `/prototype → décision → /grill-with-docs`                                                    | Question unique et résultat interprété               | Prototype jeté, décision conservée             |
| Fait externe manquant            | `/research → décision ou spec`                                                                | Sources primaires jugées suffisantes                 | Note citée, sans invention produit             |
| Issues entrantes brutes          | `/triage`, puis bug ou Main Flow                                                              | Catégorie et état approuvés avant mutation           | Issue classée et prochaine route connue        |
| Contexte à transmettre           | `/handoff`                                                                                    | Destinataire et objectif de reprise connus           | Document portable, secrets retirés             |

<a id="memo-gestion-contexte"></a>

### Continuer, `/clear`, `/compact`, `/handoff` ou sous-agent ?

| Choix      | À utiliser quand                                                                                | À éviter quand                                                                                 |
| ---------- | ----------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Continuer  | **[Officiel]** Le contexte primaire contient encore les décisions utiles à l'étape suivante.    | Le contexte est devenu majoritairement du bruit.                                               |
| `/clear`   | **[Officiel]** Tout le contexte courant est jetable et les entrées durables sont déjà publiées. | Entre grilling, spec et tickets : les décisions conversationnelles seraient perdues.           |
| `/compact` | **[Officiel]** Le même agent continue et le contexte utile doit rester, mais en plus petit.     | Un autre agent, harness ou dépôt doit reprendre.                                               |
| `/handoff` | **[Officiel]** Une autre session, personne, branche de travail ou harness doit continuer.       | La même session peut simplement poursuivre.                                                    |
| Sous-agent | **[Officiel]** Une tâche étroite et indépendante peut tourner en arrière-plan.                  | L'objectif demande des décisions humaines ou des mutations concurrentes dans le même checkout. |

<a id="section-1-getting-started"></a>

## 1. Getting Started — détaillé

**[Officiel]** Cette section se configure une fois, puis sert à trouver la bonne route. Elle n'est pas une étape à répéter avant chaque feature.

<a id="skill-setup-matt-pocock-skills"></a>

### 1.1 `/setup-matt-pocock-skills`

Source officielle : [The `/setup-matt-pocock-skills` Skill](https://www.aihero.dev/skills-setup-matt-pocock-skills)

- **What it does — [Officiel]** Configure un dépôt afin que tous les autres skills sachent comment il fonctionne. Il documente le tracker, le langage de domaine et, si nécessaire, les labels de triage sous `docs/agents/`, puis ajoute des pointeurs courts dans le fichier d'instructions chargé par l'agent.
- **When to reach for it — [Officiel]** Une fois au démarrage d'un dépôt ; de nouveau lorsque le tracker change, que les templates ont évolué ou que les conventions installées divergent du réel.
- **Prerequisites — [Officiel]** Un dépôt où la configuration peut être versionnée et un choix de tracker confirmé : GitHub via `gh`, GitLab via `glab`, Markdown local ou un autre système décrit en prose.
- **Inputs — [Officiel]** Tracker choisi ; mode de documentation du domaine ; décision d'utiliser ou non les cinq labels de triage canoniques.
- **Outputs — [Officiel]** `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, éventuellement `docs/agents/triage-labels.md`, plus un bloc `## Agent skills` dans le fichier d'instructions existant.
- **Mutations possibles — [Officiel]** Création ou mise à jour de documentation versionnée. Le skill configure les noms de labels, mais ne garantit pas leur création distante.
- **Human gates — [Officiel]** Confirmer le tracker, les labels et le modèle de domaine. Un monorepo peut nécessiter un `CONTEXT-MAP.md` ; le contexte unique reste le défaut.
- **It's working if — [Synthèse]** Les fichiers existent, les pointeurs ciblent le fichier réellement lu par Codex, le tracker correspond au remote et un skill aval peut publier sans demander où ni comment.
- **Where it fits — [Officiel]** Précondition du système, au-dessus du Main Flow.
- **What comes next — [Recommandation]** Lancer `/ask-matt` pour s'orienter ou directement le skill correspondant au travail connu.
- **Avoid when — [Officiel]** Ne pas l'exécuter à chaque ticket et ne pas modifier un `SKILL.md` managé pour y stocker des préférences de dépôt.
- **Pitfalls et limites — [Alerte]** Sous Codex, vérifier que les pointeurs utiles se trouvent dans `AGENTS.md` même si un `CLAUDE.md` existe. Créer séparément les labels GitHub absents. Les labels `wayfinder:*` sont distincts des cinq labels de triage.

Les cinq labels de triage officiels sont :

```text
needs-triage
needs-info
ready-for-agent
ready-for-human
wontfix
```

Invocation Codex recommandée :

```text
Utilise /setup-matt-pocock-skills pour configurer ce dépôt.
Explore d'abord les conventions existantes, confirme le tracker avec moi,
puis propose les fichiers et labels avant toute mutation distante.
```

<a id="skill-ask-matt"></a>

### 1.2 `/ask-matt`

Source officielle : [The `/ask-matt` Skill](https://www.aihero.dev/skills-ask-matt)

- **What it does — [Officiel]** Joue le rôle de routeur : à partir d'une situation, il recommande le skill ou la chaîne appropriée et expose les décisions qui restent humaines.
- **When to reach for it — [Officiel]** Quand le point de départ est incertain, quand deux skills semblent proches ou quand il faut décider quoi faire du contexte à la fin d'une phase.
- **Prerequisites — [Officiel]** Les skills susceptibles d'être recommandés doivent être installés. Les routes dépendant du tracker supposent que le setup est terminé.
- **Inputs — [Officiel]** Une description honnête de la situation, de ce qui est déjà décidé, de la taille probable et de l'état du contexte.
- **Outputs — [Officiel]** Une prochaine commande, sa justification et les frontières importantes. Le routeur ne lance pas le skill choisi.
- **Mutations possibles — [Officiel]** Aucune lecture ou écriture de fichier n'est nécessaire à son rôle de routage.
- **Human gates — [Officiel]** Choisir la route proposée et trancher entre continuer, clear, compact, handoff ou sous-agent.
- **It's working if — [Officiel]** Il s'arrête sur une prochaine action concrète, explique pourquoi les routes voisines ne conviennent pas et mentionne la stratégie de contexte pertinente.
- **Where it fits — [Officiel]** Au-dessus de toutes les chaînes ; jamais comme étape obligatoire au milieu d'une chaîne connue.
- **What comes next — [Officiel]** Le skill recommandé, lancé explicitement.
- **Avoid when — [Officiel]** Quand le bon skill est déjà connu et que ses prérequis sont satisfaits.
- **Pitfalls et limites — [Alerte]** Le routeur est secondaire par rapport au `SKILL.md` qu'il recommande et peut devenir obsolète. Il doit lire la source du skill avant toute affirmation importante. Une configuration managée se personnalise dans `AGENTS.md` ou `CLAUDE.md`, pas dans le skill.

Invocation Codex recommandée :

```text
Utilise /ask-matt comme routeur uniquement.
Voici la situation : <décrire le travail, ce qui est décidé et l'état du contexte>.
Recommande la prochaine commande, les prérequis manquants et la stratégie de contexte.
Ne lance pas le workflow à ma place.
```

<a id="section-2-main-flow"></a>

## 2. The Main Flow — détaillé

**[Officiel]** Le Main Flow est la colonne vertébrale idée → livraison. Il s'adapte au nombre de sessions nécessaires : une petite feature peut aller directement du grilling à l'implémentation ; un chantier plus grand produit une spec puis des tickets verticaux.

<a id="skill-grill-with-docs"></a>

### 2.1 `/grill-with-docs`

Source officielle : [The `/grill-with-docs` Skill](https://www.aihero.dev/skills-grill-with-docs)

- **What it does — [Officiel]** Mène une interview par rondes jusqu'à compréhension partagée. Les termes résolus enrichissent `CONTEXT.md` en ligne ; seules les décisions durables, surprenantes ou porteuses d'un vrai compromis deviennent des ADR.
- **When to reach for it — [Officiel]** Au début d'un changement dans un dépôt lorsque le plan, les frontières ou le vocabulaire ne sont pas encore suffisamment nets, mais peuvent être résolus dans une session.
- **Prerequisites — [Officiel]** Un dépôt inscriptible, `/grilling` et `/domain-modeling` installés, ainsi que les documents de domaine configurés.
- **Inputs — [Officiel]** L'idée, les contraintes connues, le code existant et les documents de domaine.
- **Outputs — [Officiel]** Une compréhension partagée dans la conversation, un glossaire `CONTEXT.md` affiné et, exceptionnellement, un ADR.
- **Mutations possibles — [Officiel]** Écriture ciblée dans les documents de domaine. Aucun code produit n'est implémenté.
- **Human gates — [Officiel]** Répondre aux décisions de la frontier, contredire les mauvaises hypothèses et confirmer explicitement la compréhension partagée.
- **It's working if — [Officiel]** `CONTEXT.md` reste un glossaire pur, le code peut répondre aux questions factuelles, les questions challengent le vocabulaire existant et peu ou pas d'ADR sont créés.
- **Where it fits — [Officiel]** Première étape normale du Main Flow pour un changement en dépôt.
- **What comes next — [Officiel]** `/implement` si le build tient dans une session ; `/to-spec` s'il doit survivre à plusieurs sessions.
- **Avoid when — [Officiel]** Hors dépôt (`/grill-me`), pour un effort flou sur plusieurs sessions (`/wayfinder`) ou lorsque les réponses vivent dans la tête d'une autre personne (`/to-questionnaire`).
- **Pitfalls et limites — [Alerte]** Ne pas transformer `CONTEXT.md` en spec. Ne pas créer un ADR pour chaque préférence. Conserver la même conversation jusqu'à la spec ou l'implémentation afin de ne pas perdre les décisions non publiées.

Invocation Codex recommandée :

```text
Utilise /grill-with-docs pour challenger cette feature : <idée>.
Explore le dépôt pour tous les faits vérifiables et interroge-moi uniquement sur les décisions.
Travaille par rondes jusqu'à compréhension partagée, puis recommande /implement
ou /to-spec selon le nombre de sessions réellement nécessaires.
```

<a id="skill-to-spec"></a>

### 2.2 `/to-spec`

Source officielle : [The `/to-spec` Skill](https://www.aihero.dev/skills-to-spec)

- **What it does — [Officiel]** Transforme une conversation décidée, le code et les documents de domaine en une spec publiée comme issue. Il synthétise ; il ne recommence pas la conception.
- **When to reach for it — [Officiel]** Lorsque le travail est décidé mais doit être transmis ou exécuté sur plusieurs sessions. Une carte Wayfinder résolue peut être convertie avec sa référence.
- **Prerequisites — [Officiel]** Tracker et labels configurés ; conversation réellement décidée ; contexte, ADR et code accessibles.
- **Inputs — [Officiel]** Conversation courante ou carte résolue, faits du dépôt, documents de domaine et contraintes approuvées.
- **Outputs — [Officiel]** Une issue/spec autonome comportant objectif, comportement attendu, seams de test, limites et hors périmètre.
- **Mutations possibles — [Officiel]** Publication dans le tracker configuré. Aucun code produit n'est modifié.
- **Human gates — [Officiel]** Confirmer d'abord les seams de test proposés, puis relire particulièrement ces seams et le hors périmètre avant publication.
- **It's working if — [Officiel]** La spec est écrite sans nouvelle interview, utilise le vocabulaire du domaine, n'invente rien et définit un vrai hors périmètre.
- **Where it fits — [Officiel]** Entre une décision stable et la décomposition multi-session.
- **What comes next — [Officiel]** `/to-tickets` dans la même conversation.
- **Avoid when — [Officiel]** Pour un build tenant dans une session, pour décider le produit ou comme documentation permanente après livraison.
- **Pitfalls et limites — [Alerte]** La spec est un snapshot jetable après livraison. Le skill ne garantit pas la détection des doublons dans le tracker. Un label `ready-for-agent` peut déclencher des runners autonomes : contrôler sa pose. Éviter clear ou compact entre spec et tickets.

**[Officiel] Préférence de test.** Choisir le seam existant le plus haut qui prouve le comportement, idéalement un seam principal, plutôt qu'une liste de tests couplés aux détails internes.

Invocation Codex recommandée :

```text
Utilise /to-spec à partir de la conversation décidée et du dépôt actuel.
Propose d'abord les seams de test et attends mon accord.
Ensuite, publie une spec autonome dans le tracker configuré sans ajouter de décision produit.
```

<a id="skill-to-tickets"></a>

### 2.3 `/to-tickets`

Source officielle : [The `/to-tickets` Skill](https://www.aihero.dev/skills-to-tickets)

- **What it does — [Officiel]** Décompose une spec, un plan ou une conversation en tickets autosuffisants et ordonnés par dépendances. Chaque ticket est un tracer bullet vertical : données, logique, interface et tests nécessaires à une démonstration cohérente.
- **When to reach for it — [Officiel]** Pour un build multi-session. Il peut partir directement d'une conversation décidée, mais une carte Wayfinder doit d'abord devenir une spec.
- **Prerequisites — [Officiel]** Tracker configuré et matière source stable. Les seams et frontières principales doivent être connus.
- **Inputs — [Officiel]** Spec, plan ou conversation ; état du dépôt ; contraintes et hors périmètre.
- **Outputs — [Officiel]** Liste numérotée de tickets, relations de blocage et éventuel prefactoring placé avant les tranches produit.
- **Mutations possibles — [Officiel]** Publication des tickets après approbation humaine. Aucun ticket généré ne doit être retrié par `/triage`.
- **Human gates — [Officiel]** Challenger et approuver la liste, l'ordre et les dépendances avant toute publication.
- **It's working if — [Officiel]** Chaque ticket répond à « que puis-je démontrer ? », possède des critères observables rouges au commit de base, tient dans un contexte frais et le premier ticket n'est pas bloqué.
- **Where it fits — [Officiel]** Entre spec et implémentations indépendantes.
- **What comes next — [Officiel]** Une session fraîche de `/implement <URL complète>` par ticket ; clôture et suivi restent manuels.
- **Avoid when — [Officiel]** Pour une petite feature, une carte encore floue ou une décomposition horizontale du type « base de données puis API puis UI ».
- **Pitfalls et limites — [Alerte]** Les sub-issues et liens de blocage GitHub ne sont pas toujours disponibles de manière uniforme. Ne pas inclure de chemins ou numéros de ligne fragiles dans les tickets. Une migration horizontale exceptionnellement large suit `expand → migrate par lots → contract`, avec branche d'intégration si les lots ne peuvent rester verts seuls.

Invocation Codex recommandée :

```text
Utilise /to-tickets sur <URL de la spec>.
Chaque ticket doit être une tranche verticale démontrable dans un contexte frais.
Présente d'abord la liste numérotée, les blockers et le prefactoring éventuel.
Attends mon approbation avant de créer quoi que ce soit sur GitHub.
```

<a id="skill-implement"></a>

### 2.4 `/implement`

Source officielle : [The `/implement` Skill](https://www.aihero.dev/skills-implement)

- **What it does — [Officiel]** Construit un ticket, une spec ou un petit plan déjà décidé. Il utilise les seams convenus, avance en red-green, exécute les contrôles ciblés puis complets, review le résultat et commit sur la branche courante.
- **When to reach for it — [Officiel]** Pour une unité de travail décidée et dimensionnée pour une session. Sur un grand chantier, lancer un ticket par contexte frais.
- **Prerequisites — [Officiel]** Bonne branche, référence non ambiguë — de préférence URL complète — et seams de test accordés. Le périmètre ne doit plus demander de décision produit.
- **Inputs — [Officiel]** Ticket/spec/plan, code courant, instructions du dépôt et seams de test.
- **Outputs — [Officiel]** Une tranche verticale testée, contrôlée, reviewée et commitée.
- **Mutations possibles — [Officiel]** Code, tests et commit local. Le skill ne ferme pas l'issue et n'ouvre pas automatiquement une PR.
- **Human gates — [Officiel]** Valider la reformulation initiale si elle révèle une ambiguïté ; autoriser séparément toute mutation GitHub non incluse dans l'implémentation.
- **It's working if — [Officiel]** L'objectif est reformulé au départ, `/tdd` est réellement appliqué, typecheck et tests ciblés restent fréquents, la suite complète passe une fois à la fin et le diff forme une tranche verticale.
- **Where it fits — [Officiel]** Étape de construction du Main Flow, après décision directe ou après ticketisation.
- **What comes next — [Synthèse]** Review indépendante du commit, traitement vérifié des findings, puis extension GitHub.
- **Avoid when — [Officiel]** Si le ticket réclame plusieurs sessions, si la conception est ouverte, en batch parallèle dans le même checkout ou comme mode de création de PR.
- **Pitfalls et limites — [Alerte]** Le skill ne coche ni ne ferme le ticket et ne corrige pas automatiquement tous les findings de review. Un mauvais ordre review/commit peut rendre le diff invisible à `/code-review`. Confirmer le titre après résolution d'une référence GitHub.

Les cinq temps d'une exécution saine :

1. **[Officiel] Lire et reformuler** l'objectif, les contraintes et l'état final attendu.
2. **[Officiel] Red-green par seam**, un comportement observable à la fois.
3. **[Officiel] Contrôler régulièrement** typecheck et tests ciblés.
4. **[Officiel] Exécuter une fois** la suite complète pertinente.
5. **[Synthèse] Committer, puis demander une review indépendante** depuis un point fixe visible.

Invocation Codex recommandée :

```text
Utilise /implement sur <URL complète du ticket>.
Confirme la branche et le titre, reformule le comportement attendu,
puis implémente une tranche verticale avec /tdd.
Exécute les contrôles ciblés et la suite complète pertinente, review le diff et commit.
Ne ferme pas l'issue et n'ouvre pas de PR sans autorisation distincte.
```

<a id="skill-code-review"></a>

### 2.5 `/code-review`

Source officielle : [The `/code-review` Skill](https://www.aihero.dev/skills-code-review)

- **What it does — [Officiel]** Review le diff `<fixed point>...HEAD` selon deux axes indépendants : Standards — « est-ce bien construit ? » — et Spec — « est-ce la bonne chose ? ». Les deux verdicts restent séparés.
- **When to reach for it — [Officiel]** Quand un diff commité non vide existe, à la fin d'un ticket ou sur l'ensemble d'une branche depuis son branch point.
- **Prerequisites — [Officiel]** Fixed point valide ; commits visibles ; règles du dépôt ; spec trouvable depuis le commit, une URL fournie ou les emplacements configurés. Sans spec, l'axe Spec est proprement omis.
- **Inputs — [Officiel]** Référence Git de départ, HEAD, règles du dépôt, spec et documents de domaine pertinents.
- **Outputs — [Officiel]** Deux blocs de findings distincts, chacun sourcé par une règle, un smell, un hunk ou une ligne de spec, avec la pire sévérité par axe.
- **Mutations possibles — [Officiel]** Aucune correction automatique : une review produit des hypothèses à vérifier.
- **Human gates — [Synthèse]** Sélectionner les findings actionnables, vérifier leur validité et autoriser les corrections puis les réponses/résolutions GitHub.
- **It's working if — [Officiel]** Le skill refuse une référence invalide ou un diff vide, sépare les axes et n'invente pas de spec.
- **Where it fits — [Officiel]** Fin du Main Flow ou contrôle autonome d'un diff existant.
- **What comes next — [Recommandation]** Vérification factuelle, correction des findings retenus, nouveaux checks, puis publication ou mise à jour de la PR.
- **Avoid when — [Officiel]** Pour scanner tout le codebase, diagnostiquer un bug précis ou demander une boucle automatique « jusqu'à clean ».
- **Pitfalls et limites — [Alerte]** Le diff exclut les changements non commités. Le nom peut entrer en collision avec un `/code-review` natif du harness. Une review fraîche et indépendante est préférable ; ses findings restent des hypothèses, pas des preuves.

Invocation Codex recommandée :

```text
Utilise le skill AI Hero /code-review sur <branche-de-base-ou-commit>...HEAD.
Garde les axes Standards et Spec séparés.
Pour chaque finding, cite la règle ou l'exigence violée et l'emplacement du diff.
Ne modifie rien ; je sélectionnerai ensuite les findings à traiter.
```

<a id="section-3-shaping"></a>

## 3. Shaping — explorer avant de décider

**[Officiel]** Les skills de shaping répondent à une question ouverte et renvoient une décision ou un fait vers le Main Flow. Ils n'implémentent pas directement la feature finale.

<a id="skill-wayfinder"></a>

### 3.1 `/wayfinder`

Source officielle : [The `/wayfinder` Skill](https://www.aihero.dev/skills-wayfinder)

- **What it does — [Officiel]** Cartographie un effort flou et multi-session sous forme d'une issue map et de tickets de décision.
- **When to reach for it — [Officiel]** Quand la destination générale est connue mais que plusieurs décisions dépendantes empêchent encore une spec fiable.
- **Prerequisites — [Officiel]** Tracker et opérations Wayfinding configurés ; effort assez large pour justifier plusieurs sessions.
- **Inputs — [Officiel]** Objectif, contraintes connues et faits explorables du dépôt.
- **Outputs — [Officiel]** Une carte, une frontier de décisions ouvertes et quatre types de tickets possibles : grilling, prototype, research et task de déblocage.
- **Mutations possibles — [Officiel]** Création et mise à jour d'issues de décision ; aucun code produit final.
- **Human gates — [Officiel]** Les tickets de grilling et prototype nécessitent une participation humaine ; la frontier n'avance que lorsque les décisions précédentes sont résolues.
- **It's working if — [Officiel]** La frontier ne contient que les tickets ouverts, non bloqués et non réclamés ; chaque résolution débloque réellement la carte.
- **Where it fits — [Officiel]** On-ramp du Main Flow pour les grands efforts encore brumeux.
- **What comes next — [Officiel]** Une carte vidée passe à `/to-spec`, pas directement à l'implémentation, sauf si l'effort est devenu petit.
- **Avoid when — [Officiel]** Pour une décision faisable dans une seule conversation ou une feature déjà claire.
- **Pitfalls et limites — [Alerte]** Les labels et relations Wayfinder peuvent exiger une configuration GitHub manuelle. Le skill planifie : il n'autorise pas l'implémentation.

Invocation Codex recommandée :

```text
Utilise /wayfinder pour cartographier cet effort multi-session : <objectif>.
Explore le dépôt pour établir les faits, puis crée une map de décisions et sa frontier.
Fais-moi trancher les tickets HITL et demande mon autorisation avant toute mutation GitHub.
Arrête-toi quand la map est résolue ; recommande alors /to-spec sans implémenter la feature.
```

<a id="skill-prototype"></a>

### 3.2 `/prototype`

Source officielle : [The `/prototype` Skill](https://www.aihero.dev/skills-prototype)

- **What it does — [Officiel]** Produit du code jetable pour répondre à une question de design impossible à résoudre uniquement par la discussion.
- **When to reach for it — [Officiel]** Pour comparer des variantes UI, tester une interaction, un état ou une logique de démonstration en une session.
- **Prerequisites — [Officiel]** Une question formulable en une phrase et une branche dédiée `prototype/<name>`.
- **Inputs — [Officiel]** Question unique, contraintes minimales et critères permettant d'interpréter le résultat.
- **Outputs — [Officiel]** Démonstration manipulable et réponse à la question ; la décision durable référence le prototype.
- **Mutations possibles — [Officiel]** Code volontairement jetable, sans exigences de tests, robustesse ou persistance.
- **Human gates — [Officiel]** Conduire ou observer le prototype, comparer les variantes et choisir la réponse.
- **It's working if — [Officiel]** Des parties prenantes non techniques peuvent l'utiliser et la question reçoit une réponse dans une session.
- **Where it fits — [Officiel]** Branche de shaping qui revient ensuite au grilling ou à Wayfinder.
- **What comes next — [Synthèse]** Conserver la décision, supprimer le prototype, puis reprendre le Main Flow.
- **Avoid when — [Officiel]** Si la question peut être tranchée par conversation ou si le code est destiné à être mergé.
- **Pitfalls et limites — [Alerte]** Une branche de prototype ne doit jamais être fusionnée. Éviter que le code jetable acquière silencieusement des attentes de production.

Invocation Codex recommandée :

```text
Utilise /prototype pour répondre à cette question unique : <question de design>.
Inspecte les contraintes existantes, puis construis la démonstration minimale sur une branche prototype/<name>.
Présente le résultat pour que je choisisse ; n'ajoute ni robustesse, ni tests de production, ni persistance.
Termine avec une réponse à la question et la marche à suivre pour jeter le code puis reprendre le grilling.
```

<a id="skill-research"></a>

### 3.3 `/research`

Source officielle : [The `/research` Skill](https://www.aihero.dev/skills-research)

- **What it does — [Officiel]** Délègue une question étroite à un agent en arrière-plan et produit un fichier Markdown cité à partir de sources primaires.
- **When to reach for it — [Officiel]** Quand un fait externe, précis et potentiellement changeant manque à une décision ou une spec.
- **Prerequisites — [Officiel]** Question de recherche bornée et sources propriétaires identifiables : documentation officielle, code source, spec ou API first-party.
- **Inputs — [Officiel]** Une seule tâche de recherche et le niveau de preuve attendu.
- **Outputs — [Officiel]** Un fichier Markdown unique, chaque affirmation étant reliée à sa source primaire.
- **Mutations possibles — [Officiel]** Création d'une note de recherche ; aucune décision produit automatique.
- **Human gates — [Synthèse]** Évaluer si les preuves répondent vraiment à la question et séparer fait, inférence et recommandation.
- **It's working if — [Officiel]** Un seul agent de fond, un seul fichier, des liens officiels et un périmètre étroit.
- **Where it fits — [Officiel]** Branche AFK de Wayfinder ou détour ponctuel avant décision/spec.
- **What comes next — [Synthèse]** Réinjecter les faits dans le grilling, la carte ou la spec.
- **Avoid when — [Officiel]** Pour arbitrer une préférence produit, faire une revue générale du marché ou déléguer une question trop large.
- **Pitfalls et limites — [Alerte]** Les agents imbriqués peuvent être limités par le harness. Une réponse citée reste datée : conserver la date de vérification.

Invocation Codex recommandée :

```text
Utilise /research pour répondre à cette question bornée : <question factuelle>.
Cherche uniquement dans les sources primaires propriétaires du sujet et distingue faits, inférences et inconnues.
Produis un seul fichier Markdown cité ; ne prends aucune décision produit et ne modifie pas le code.
Arrête-toi quand chaque affirmation importante possède une source et indique comment réinjecter le résultat dans le workflow.
```

<a id="section-4-upkeep"></a>

## 4. Upkeep — garder le système sain

**[Officiel]** Upkeep transforme bugs, dette et issues brutes en travail suffisamment défini pour rejoindre le Main Flow.

<a id="skill-improve-codebase-architecture"></a>

### 4.1 `/improve-codebase-architecture`

Source officielle : [The `/improve-codebase-architecture` Skill](https://www.aihero.dev/skills-improve-codebase-architecture)

- **What it does — [Officiel]** Analyse les zones chaudes et les candidats à des modules profonds, puis produit un rapport visuel temporaire sans modifier le code.
- **When to reach for it — [Officiel]** Périodiquement ou avant un gros build lorsque l'architecture rend les changements coûteux.
- **Prerequisites — [Officiel]** Codebase inspectable et `/codebase-design` disponible comme vocabulaire.
- **Inputs — [Officiel]** Dépôt, historique ou signaux de churn et frontières existantes.
- **Outputs — [Officiel]** Rapport HTML des opportunités, avec candidats à challenger.
- **Mutations possibles — [Officiel]** Artefact de rapport temporaire seulement ; zéro refactor automatique.
- **Human gates — [Officiel]** Choisir un candidat qui rendra un changement concret plus facile.
- **It's working if — [Synthèse]** Le rapport relie une friction observable à une interface plus profonde et à un changement futur précis.
- **Where it fits — [Officiel]** Générateur de travail en amont du Main Flow.
- **What comes next — [Officiel]** `/grill-with-docs` sur le candidat, puis spec/tickets si nécessaire.
- **Avoid when — [Officiel]** Pour demander un refactor global sans changement cible ou pour corriger directement un bug.
- **Pitfalls et limites — [Alerte]** Le rapport n'est pas une autorisation d'implémentation. Appliquer « make the change easy, then make the easy change » à un besoin réel.

Invocation Codex recommandée :

```text
Utilise /improve-codebase-architecture pour analyser ce changement rendu difficile : <changement cible>.
Explore les zones chaudes, interfaces et dépendances du dépôt, puis produis le rapport visuel prévu par le skill.
Ne refactore aucun code ; présente les candidats et laisse-moi en sélectionner un.
Termine avec un candidat relié à une friction observable et recommande /grill-with-docs pour le cadrer.
```

<a id="skill-diagnosing-bugs"></a>

### 4.2 `/diagnosing-bugs`

Source officielle : [The `/diagnosing-bugs` Skill](https://www.aihero.dev/skills-diagnosing-bugs)

- **What it does — [Officiel]** Impose une boucle de diagnostic fondée sur une reproduction observable avant toute correction.
- **When to reach for it — [Officiel]** Pour un bug confirmé, difficile, intermittent ou mal localisé.
- **Prerequisites — [Officiel]** Une commande, un test ou une interaction pouvant devenir rouge puis verte.
- **Inputs — [Officiel]** Symptôme, environnement, reproduction et historique pertinent.
- **Outputs — [Officiel]** Cause prouvée, test de régression et correction minimale, instrumentation retirée.
- **Mutations possibles — [Officiel]** Tests, instrumentation temporaire puis fix une fois la cause isolée.
- **Human gates — [Synthèse]** Confirmer la reproduction et le périmètre de correction avant toute extension opportuniste.
- **It's working if — [Officiel]** Une variable est testée à la fois, les hypothèses sont classées et la même reproduction passe du rouge au vert.
- **Where it fits — [Officiel]** On-ramp bug vers `/implement` et `/tdd`.
- **What comes next — [Synthèse]** Implémentation test-first de la correction, review et livraison GitHub.
- **Avoid when — [Officiel]** Quand le comportement attendu n'est pas décidé ou qu'aucune reproduction crédible n'existe encore.
- **Pitfalls et limites — [Alerte]** Ne pas théoriser avant le rouge. Le skill peut être auto-invoqué trop largement : réserver sa boucle lourde aux bugs réellement difficiles.

Invocation Codex recommandée :

```text
Utilise /diagnosing-bugs sur ce symptôme confirmé : <symptôme et environnement>.
Explore le dépôt et obtiens d'abord une reproduction rouge minimale avant de proposer une cause.
Classe 3 à 5 hypothèses et n'instrumente qu'une variable à la fois ; confirme avec moi le périmètre du fix.
Termine seulement lorsque la cause est prouvée et la reproduction passe au vert avec un test de régression, puis recommande /implement.
```

Les six phases officielles : reproduction tight → minimisation → 3 à 5 hypothèses classées → instrumentation d'une variable → fix avec test de régression → nettoyage.

<a id="skill-resolving-merge-conflicts"></a>

### 4.3 `/resolving-merge-conflicts`

Source officielle : [The `/resolving-merge-conflicts` Skill](https://www.aihero.dev/skills-resolving-merge-conflicts)

- **What it does — [Officiel]** Termine un merge ou rebase déjà conflictuel, hunk par hunk, après avoir reconstruit les intentions des deux côtés.
- **When to reach for it — [Officiel]** Quand Git signale des conflits actifs.
- **Prerequisites — [Officiel]** Opération de merge/rebase en cours, commits, PR et issues consultables.
- **Inputs — [Officiel]** Hunks conflictuels et contexte d'intention des branches.
- **Outputs — [Officiel]** Résolution explicitant la conservation des deux intentions ou le compromis choisi, checks verts et commit/résultat de rebase.
- **Mutations possibles — [Officiel]** Résolution des fichiers et finalisation de l'opération Git.
- **Human gates — [Officiel]** Trancher tout conflit sémantique où les deux intentions ne peuvent coexister.
- **It's working if — [Synthèse]** Chaque hunk a une justification, les marqueurs ont disparu et les contrôles pertinents passent.
- **Where it fits — [Officiel]** Skill autonome de maintenance de branche.
- **What comes next — [Recommandation]** Nouvelle review du diff final, push prudent et retour au workflow de PR.
- **Avoid when — [Officiel]** Avant qu'un conflit existe ou comme excuse pour écraser une branche entière.
- **Pitfalls et limites — [Alerte]** Le skill ne doit pas abort l'opération. Une résolution syntaxiquement valide peut encore perdre une intention produit : lire l'historique avant d'éditer.

Invocation Codex recommandée :

```text
Utilise /resolving-merge-conflicts sur l'opération Git actuellement conflictuelle.
Lis les commits, PR, issues et deux versions de chaque hunk pour reconstruire leurs intentions.
Préserve les deux intentions quand c'est possible et demande-moi de trancher tout compromis sémantique ; n'abandonne pas l'opération.
Termine lorsque tous les hunks sont justifiés, les marqueurs absents et les checks pertinents verts, puis recommande une nouvelle review.
```

<a id="skill-triage"></a>

### 4.4 `/triage`

Source officielle : [The `/triage` Skill](https://www.aihero.dev/skills-triage)

- **What it does — [Officiel]** Classe les issues/PR entrantes et produit un brief durable permettant de choisir la suite.
- **When to reach for it — [Officiel]** Sur du travail externe brut qui n'a pas encore été qualifié.
- **Prerequisites — [Officiel]** Tracker, catégories et cinq labels d'état configurés.
- **Inputs — [Officiel]** Issue ou PR entrante, reproduction, doublons et décisions antérieures pertinentes.
- **Outputs — [Officiel]** Une catégorie — bug ou enhancement —, un état canonique et un brief sans chemins ou lignes fragiles.
- **Mutations possibles — [Officiel]** Labels/commentaire uniquement après présentation et approbation.
- **Human gates — [Officiel]** Valider la recommandation avant toute mutation distante.
- **It's working if — [Officiel]** Reproductibilité, redondance et rejet antérieur ont été vérifiés ; une seule catégorie et un seul état sont proposés.
- **Where it fits — [Officiel]** Entrée d'Upkeep qui route ensuite vers diagnostic, clarification ou Main Flow.
- **What comes next — [Synthèse]** `/diagnosing-bugs`, demande d'information, rejet, réalisation humaine ou Main Flow selon l'état.
- **Avoid when — [Officiel]** Pour les tickets créés par `/to-tickets` ou pour retraiter automatiquement un backlog déjà qualifié.
- **Pitfalls et limites — [Alerte]** Le skill recommande avant de muter. Il ne faut pas inventer d'aliases pour les cinq labels canoniques.

Invocation Codex recommandée :

```text
Utilise /triage sur cette issue ou PR entrante : <URL complète>.
Vérifie les faits découvrables, la reproduction, les doublons et les rejets antérieurs.
Propose une seule catégorie et un seul état canonique, puis attends mon approbation avant tout label ou commentaire GitHub.
Termine avec un brief durable et la prochaine route recommandée ; ne retrie jamais un ticket généré par /to-tickets.
```

<a id="skill-wizard"></a>

### 4.5 `/wizard`

Source officielle : [The `/wizard` Skill](https://www.aihero.dev/skills-wizard)

- **What it does — [Officiel]** Génère un script Bash interactif guidant un humain dans une configuration, un dashboard ou une migration manuelle.
- **When to reach for it — [Officiel]** Quand le travail doit rester piloté par un humain mais gagner en répétabilité et en sécurité.
- **Prerequisites — [Officiel]** Liste d'étapes et points de confirmation connus.
- **Inputs — [Officiel]** Procédure, validations, secrets requis et stratégie de reprise.
- **Outputs — [Officiel]** Script interactif validé statiquement.
- **Mutations possibles — [Officiel]** Création du script ; l'agent ne l'exécute pas.
- **Human gates — [Officiel]** Confirmer la liste d'étapes puis exécuter le wizard soi-même.
- **It's working if — [Officiel]** `bash -n` et, si disponible, ShellCheck passent ; les secrets sont saisis hors contexte et chaque étape risquée demande confirmation.
- **Where it fits — [Officiel]** Skill autonome d'exploitation ou d'onboarding.
- **What comes next — [Recommandation]** Exécution humaine, collecte du résultat et suppression du script s'il est réellement éphémère.
- **Avoid when — [Officiel]** Pour automatiser silencieusement une mutation ou quand une commande non interactive suffit.
- **Pitfalls et limites — [Alerte]** Conserver le script seulement si l'onboarding est répétable ; sinon il devient vite une copie obsolète de la procédure.

Invocation Codex recommandée :

```text
Utilise /wizard pour guider un humain dans cette procédure : <setup ou migration>.
Explore les commandes et validations disponibles, puis présente-moi la liste des étapes avant de générer le script.
Crée un Bash interactif avec confirmations et saisie des secrets hors contexte ; ne l'exécute jamais.
Termine après validation par bash -n et ShellCheck si disponible, en précisant si le script doit être conservé ou supprimé.
```

<a id="section-5-productivity"></a>

## 5. Productivity Skills — workflows humains

<a id="skill-grill-me"></a>

### 5.1 `/grill-me`

Source officielle : [The `/grill-me` Skill](https://www.aihero.dev/skills-grill-me)

- **What it does — [Officiel]** Interviewe sans écrire d'artefact pour aligner une idée, dans ou hors dépôt.
- **When to reach for it — [Officiel]** Pour une réflexion stateless ou hors codebase ; Plan mode désactivé est recommandé.
- **Prerequisites — [Officiel]** `/grilling` installé et disponibilité humaine pour répondre par rondes.
- **Inputs — [Officiel]** Idée, contraintes et décisions déjà prises.
- **Outputs — [Officiel]** Compréhension partagée dans la conversation.
- **Mutations possibles — [Officiel]** Aucune.
- **Human gates — [Officiel]** Contredire, préciser et confirmer lorsque toute la frontier est résolue.
- **It's working if — [Officiel]** Les faits sont cherchés par l'agent et seules les décisions sont posées à l'humain.
- **Where it fits — [Officiel]** Pré-shaping ou réflexion autonome ; équivalent sans docs de `/grill-with-docs`.
- **What comes next — [Synthèse]** Main Flow, questionnaire ou prototype selon la réponse.
- **Avoid when — [Officiel]** Si les décisions doivent durablement mettre à jour le modèle de domaine du dépôt.
- **Pitfalls et limites — [Alerte]** Une question impossible à trancher verbalement doit devenir un prototype, pas une ronde infinie.

Invocation Codex recommandée :

```text
Utilise /grill-me pour challenger cette idée sans produire d'artefact : <idée>.
Explore toi-même tous les faits accessibles et organise uniquement mes décisions en design tree et frontier.
Interroge-moi par rondes, recommande tes choix et attends mes réponses avant d'ouvrir les branches dépendantes.
Arrête-toi lorsque la frontier est vide et que je confirme la compréhension partagée, puis recommande la prochaine route.
```

<a id="skill-handoff"></a>

### 5.2 `/handoff`

Source officielle : [The `/handoff` Skill](https://www.aihero.dev/skills-handoff)

- **What it does — [Officiel]** Produit un Markdown portable permettant à une autre session, personne ou harness de continuer.
- **When to reach for it — [Officiel]** Lors d'un changement de contexte réel : autre agent, dépôt, environnement ou collègue.
- **Prerequisites — [Officiel]** Destinataire et objectif de reprise identifiés.
- **Inputs — [Officiel]** État courant, décisions, références durables, diff et travail restant.
- **Outputs — [Officiel]** Note compacte qui référence les specs/issues/diffs au lieu de les recopier.
- **Mutations possibles — [Officiel]** Création d'un fichier temporaire de passation.
- **Human gates — [Synthèse]** Vérifier que le destinataire peut accéder aux références et qu'aucun secret n'est transmis.
- **It's working if — [Officiel]** La reprise ne dépend pas de l'ancien contexte et la note reste plus petite que les sources liées.
- **Where it fits — [Officiel]** Frontière entre deux contextes, jamais étape automatique du Main Flow.
- **What comes next — [Recommandation]** Ouvrir la nouvelle session avec la note et vérifier l'état vivant avant toute mutation.
- **Avoid when — [Officiel]** Si continuer, clear, compact ou un sous-agent suffit.
- **Pitfalls et limites — [Alerte]** Les fichiers temporaires Codex peuvent disparaître ; placer la passation à un emplacement durable si une reprise différée est attendue.

Invocation Codex recommandée :

```text
Utilise /handoff pour transmettre cette session à <personne, agent ou harness> afin de <objectif de reprise>.
Inspecte l'état Git, les validations et les références durables ; lie les issues, specs, commits et diffs au lieu de les recopier.
Retire tout secret et demande-moi où enregistrer la note seulement si aucun emplacement durable n'est découvrable.
Termine avec un Markdown autonome qui distingue acquis, travail restant et première vérification de la session suivante.
```

<a id="skill-to-questionnaire"></a>

### 5.3 `/to-questionnaire`

Source officielle : [The `/to-questionnaire` Skill](https://www.aihero.dev/skills-to-questionnaire)

- **What it does — [Officiel]** Transforme les questions ouvertes détenues par une personne précise en questionnaire Markdown.
- **When to reach for it — [Officiel]** Quand les faits ou décisions vivent dans la tête d'un expert, client ou stakeholder absent.
- **Prerequisites — [Officiel]** Un destinataire unique et une date/forme de retour attendue.
- **Inputs — [Officiel]** Contexte minimal et décisions réellement bloquantes.
- **Outputs — [Officiel]** Un questionnaire dans le répertoire courant, prêt à envoyer manuellement.
- **Mutations possibles — [Officiel]** Création du document ; aucun envoi automatique.
- **Human gates — [Officiel]** Confirmer destinataire, formulation et canal d'envoi.
- **It's working if — [Officiel]** Chaque question change le plan et une personne peut répondre sans lire tout le projet.
- **Where it fits — [Officiel]** Branche humaine de shaping ou de grilling.
- **What comes next — [Officiel]** Réinjecter les réponses dans `/grilling` ou `/grill-with-docs`.
- **Avoid when — [Officiel]** Pour des faits que l'agent peut chercher dans le dépôt ou une documentation primaire.
- **Pitfalls et limites — [Alerte]** Un questionnaire traite un destinataire par exécution ; éviter le sondage générique sans propriétaire de réponse.

Invocation Codex recommandée :

```text
Utilise /to-questionnaire pour obtenir de <destinataire précis> les décisions manquantes sur <sujet>.
Explore d'abord le dépôt et les sources disponibles afin de ne conserver que les questions impossibles à résoudre sans cette personne.
Présente le questionnaire et son emplacement ; ne l'envoie pas et ne suppose aucune réponse.
Termine avec un document autonome, une échéance de retour explicite et la consigne de réinjecter les réponses dans /grilling.
```

<a id="skill-teach"></a>

### 5.4 `/teach`

Source officielle : [The `/teach` Skill](https://www.aihero.dev/skills-teach)

- **What it does — [Officiel]** Crée un workspace d'apprentissage multi-session : mission, ressources, leçons, références, traces et notes.
- **When to reach for it — [Officiel]** Pour maîtriser progressivement un sujet, pas pour obtenir une réponse ponctuelle.
- **Prerequisites — [Officiel]** Une mission unique, du temps sur plusieurs sessions et des sources vérifiables.
- **Inputs — [Officiel]** Objectif d'apprentissage, niveau actuel et contraintes.
- **Outputs — [Officiel]** Curriculum vivant avec exercices, quiz, notes et références.
- **Mutations possibles — [Officiel]** Création de plusieurs artefacts dans un workspace ; un dépôt dédié est recommandé.
- **Human gates — [Officiel]** Réaliser les exercices et valider la compréhension, pas seulement lire les résumés.
- **It's working if — [Synthèse]** Les sessions se construisent les unes sur les autres et les réponses/quiz sont vérifiables dans les sources.
- **Where it fits — [Officiel]** Productivité personnelle, hors cycle de livraison d'une feature.
- **What comes next — [Officiel]** Leçon suivante guidée par la mission et les traces.
- **Avoid when — [Officiel]** Pour une recherche unique ou pour documenter un produit en construction.
- **Pitfalls et limites — [Alerte]** Une mission trop large transforme le workspace en dépôt de liens ; garder un objectif mesurable.

Invocation Codex recommandée :

```text
Utilise /teach pour construire un parcours multi-session vers cette mission mesurable : <objectif d'apprentissage>.
Évalue mon niveau à partir des éléments fournis et recherche des ressources vérifiables adaptées.
Propose la structure du workspace et attends mon accord avant de créer les artefacts d'apprentissage.
Termine cette session avec une leçon, un exercice vérifiable et la trace exacte permettant à la session suivante de continuer.
```

<a id="skill-wait-what"></a>

### 5.5 `/wait-what`

Source officielle : [The `/wait-what` Skill](https://www.aihero.dev/skills-wait-what)

- **What it does — [Officiel]** Reformule le dernier passage en langage simple et explicite la prémisse manquante.
- **When to reach for it — [Officiel]** Dès qu'une explication devient trop dense, abstraite ou dépend d'un terme de domaine implicite.
- **Prerequisites — [Officiel]** Passage précédent et, s'il existe, `CONTEXT.md` accessible.
- **Inputs — [Officiel]** Dernière explication incomprise.
- **Outputs — [Officiel]** Reformulation plus courte et plus claire.
- **Mutations possibles — [Officiel]** Aucune.
- **Human gates — [Synthèse]** Dire si la nouvelle prémisse résout réellement l'incompréhension.
- **It's working if — [Officiel]** La réponse est plus courte, en langage ordinaire, sans devenir télégraphique.
- **Where it fits — [Officiel]** À tout moment, dans n'importe quelle chaîne.
- **What comes next — [Recommandation]** Reprendre l'étape interrompue avec le vocabulaire clarifié.
- **Avoid when — [Synthèse]** Quand le problème est une décision manquante plutôt qu'une explication opaque.
- **Pitfalls et limites — [Alerte]** « Plus court » ne signifie pas supprimer la causalité ou les prérequis essentiels.

Invocation Codex recommandée :

```text
Utilise /wait-what sur ta dernière explication à propos de <passage ou terme>.
Relis le contexte et le glossaire disponible pour identifier la prémisse ou le terme implicite qui me manque.
Reformule en français simple et plus court, sans modifier de fichier ni prendre de nouvelle décision.
Termine par une explication que je peux reformuler moi-même, puis reprends uniquement si je te le confirme.
```

<a id="skill-writing-for-agents"></a>

### 5.6 `/writing-for-agents`

Source officielle : [The `/writing-for-agents` Skill](https://www.aihero.dev/skills-writing-for-agents)

- **What it does — [Officiel]** Fournit les principes d'écriture des skills, instructions, specs, prompts et documents lus par des agents.
- **When to reach for it — [Officiel]** Lors de la création ou révision de tout document qui doit déclencher un comportement agentique prévisible.
- **Prerequisites — [Officiel]** Connaître le lecteur, les branches d'invocation et le comportement attendu.
- **Inputs — [Officiel]** Document existant ou objectif, environnement et sources de vérité.
- **Outputs — [Officiel]** Document hiérarchisé, avec pointeurs déclenchables et critères de complétion observables.
- **Mutations possibles — [Officiel]** Réécriture de documentation ou de skills selon l'autorisation donnée.
- **Human gates — [Synthèse]** Valider les règles qui changent réellement le comportement et supprimer les no-ops.
- **It's working if — [Officiel]** Les étapes précèdent la référence, les branches spécialisées utilisent la divulgation progressive et chaque étape possède une fin vérifiable.
- **Where it fits — [Officiel]** Couche de référence sous toute la documentation consommée par un agent.
- **What comes next — [Recommandation]** Tester le document sur ses branches réelles et corriger les variations observées.
- **Avoid when — [Synthèse]** Pour ajouter du contexte déjà facilement découvrable dans l'environnement.
- **Pitfalls et limites — [Alerte]** Duplication, négations, pointeurs faibles et documents tentaculaires diluent l'attention. Une seule source de vérité par règle.

Invocation Codex recommandée :

```text
Utilise /writing-for-agents pour créer ou réviser ce document consommé par un agent : <document et objectif>.
Explore l'environnement pour laisser les faits facilement découvrables dans leur source de vérité et identifier les vraies branches d'invocation.
Propose la hiérarchie, les pointeurs et critères de complétion ; attends mon accord avant toute réécriture substantielle.
Termine lorsque chaque règle vit à un seul endroit, chaque étape a une fin observable et les no-ops ont été retirés.
```

<a id="section-6-reference"></a>

## 6. Reference Skills — vocabulaire et règles partagés

**[Officiel]** Ces skills ne conduisent généralement pas un workflow complet. D'autres skills les invoquent ou s'appuient sur leur vocabulaire.

<a id="skill-codebase-design"></a>

### 6.1 `/codebase-design`

Source officielle : [The `/codebase-design` Skill](https://www.aihero.dev/skills-codebase-design)

- **What it does — [Officiel]** Définit le vocabulaire des modules profonds : module, interface, depth/leverage, seam, adapter et locality.
- **When to reach for it — [Officiel]** Pour discuter architecture, interfaces et seams avec des termes stables.
- **Prerequisites — [Officiel]** Une forme de module observable dans le codebase.
- **Inputs — [Officiel]** Structure, interfaces et changements attendus.
- **Outputs — [Officiel]** Cadre d'analyse ; aucun plan automatique.
- **Mutations possibles — [Officiel]** Aucune par défaut.
- **Human gates — [Synthèse]** Choisir les compromis architecturaux ; le vocabulaire ne décide pas à la place du produit.
- **It's working if — [Officiel]** L'interface sert de surface de test, le deletion test éclaire la profondeur et les abstractions répondent à un changement réel.
- **Where it fits — [Officiel]** Sous architecture, TDD et code review.
- **What comes next — [Synthèse]** Grilling ou Main Flow avec interfaces et seams mieux nommés.
- **Avoid when — [Officiel]** Pour créer un seam spéculatif avant l'existence de deux adapters ou besoins concrets.
- **Pitfalls et limites — [Alerte]** Plus de couches ne signifie pas module plus profond ; mesurer la complexité cachée derrière une interface simple.

Invocation Codex recommandée :

```text
Utilise /codebase-design comme grille d'analyse sur ce module ou changement : <cible>.
Explore ses interfaces, dépendances, seams et coûts de modification en utilisant le vocabulaire officiel.
Ne refactore rien et ne transforme pas l'analyse en spec ; présente les compromis pour que je choisisse.
Termine avec une conclusion sur la profondeur du module et le prochain workflow pertinent.
```

<a id="skill-domain-modeling"></a>

### 6.2 `/domain-modeling`

Source officielle : [The `/domain-modeling` Skill](https://www.aihero.dev/skills-domain-modeling)

- **What it does — [Officiel]** Aiguise le langage ubiquitaire et le conserve dans `CONTEXT.md`, avec une barre haute pour les ADR.
- **When to reach for it — [Officiel]** Quand plusieurs mots désignent la même chose, qu'un terme masque des concepts distincts ou qu'une règle métier reste ambiguë.
- **Prerequisites — [Officiel]** Documents de domaine configurés et faits du code accessibles.
- **Inputs — [Officiel]** Vocabulaire courant, code et décisions humaines.
- **Outputs — [Officiel]** Glossaire cohérent et rares ADR durables.
- **Mutations possibles — [Officiel]** Mise à jour du modèle de domaine, pas du code produit.
- **Human gates — [Officiel]** Choisir les mots qui reflètent réellement le métier.
- **It's working if — [Synthèse]** Un concept possède un nom stable, les distinctions métier apparaissent dans le code et le glossaire n'est ni spec ni journal.
- **Where it fits — [Officiel]** Sous `/grill-with-docs` et les discussions de conception.
- **What comes next — [Synthèse]** Spec ou implémentation utilisant ce vocabulaire.
- **Avoid when — [Officiel]** Pour écrire des exigences ou planifier des tâches.
- **Pitfalls et limites — [Alerte]** Documenter tous les noms historiques conserve l'ambiguïté ; choisir un langage canonique.

Invocation Codex recommandée :

```text
Utilise /domain-modeling pour clarifier le vocabulaire de ce domaine : <contexte ou termes ambigus>.
Explore le code et les documents pour établir les usages actuels, puis fais-moi trancher les distinctions métier.
Mets à jour uniquement le glossaire prévu et réserve les ADR aux décisions durables à fort compromis ; n'écris ni spec ni code produit.
Termine lorsqu'un langage canonique est partagé et indique comment l'utiliser dans le prochain grilling ou la spec.
```

<a id="skill-grilling"></a>

### 6.3 `/grilling`

Source officielle : [The `/grilling` Skill](https://www.aihero.dev/skills-grilling)

- **What it does — [Officiel]** Fournit le moteur d'interview : design tree, frontier et rondes de décisions.
- **When to reach for it — [Officiel]** Directement pour une interview sans artefact ou indirectement via `/grill-me` et `/grill-with-docs`.
- **Prerequisites — [Officiel]** Sujet et disponibilité du décideur humain.
- **Inputs — [Officiel]** Décisions ouvertes et faits explorables.
- **Outputs — [Officiel]** Compréhension partagée lorsque la frontier est vide.
- **Mutations possibles — [Officiel]** Aucune en invocation simple.
- **Human gates — [Officiel]** Répondre à toutes les décisions de la frontier et confirmer l'état partagé.
- **It's working if — [Officiel]** L'agent cherche les faits, pose toutes les décisions actuellement déblocables dans une ronde et attend avant d'ouvrir les branches dépendantes.
- **Where it fits — [Officiel]** Sous les skills d'interview et tickets Wayfinder HITL.
- **What comes next — [Synthèse]** Artefact ou workflow choisi par le skill appelant.
- **Avoid when — [Officiel]** Pour poser à l'humain une question dont la réponse existe dans le dépôt ou une source accessible.
- **Pitfalls et limites — [Alerte]** Une frontier incomplète laisse des hypothèses silencieuses ; une question dépendante posée trop tôt force l'utilisateur à deviner.

Invocation Codex recommandée :

```text
Utilise /grilling sur cette décision : <plan, idée ou choix>.
Construis le design tree, cherche toi-même tous les faits accessibles et rassemble la frontier actuellement déblocable.
Pose les décisions par rondes avec ta recommandation, puis attends mes réponses avant les branches dépendantes ; ne crée aucun artefact.
Arrête-toi seulement lorsque la frontier est vide et que je confirme notre compréhension partagée.
```

<a id="skill-tdd"></a>

### 6.4 `/tdd`

Source officielle : [The `/tdd` Skill](https://www.aihero.dev/skills-tdd)

- **What it does — [Officiel]** Définit la discipline red-green pour construire un comportement concret à travers des seams convenus.
- **When to reach for it — [Officiel]** Invoqué par `/implement` ou pour cadrer une boucle test-first spécifique.
- **Prerequisites — [Officiel]** Comportement observable, seam confirmé et vocabulaire `/codebase-design`.
- **Inputs — [Officiel]** Critère de comportement, code de base et surface de test.
- **Outputs — [Officiel]** Tranches verticales qui passent successivement du rouge au vert.
- **Mutations possibles — [Officiel]** Tests et code minimal requis pour chaque comportement.
- **Human gates — [Synthèse]** Confirmer que le seam prouve le comportement plutôt qu'un détail interne.
- **It's working if — [Officiel]** Chaque boucle commence par un rouge crédible, produit le vert avec un changement minimal et utilise des mocks uniquement aux frontières externes.
- **Where it fits — [Officiel]** Référence sous `/implement`, désormais classée dans la section 6.
- **What comes next — [Officiel]** Comportement suivant, puis contrôles complets et review ; le refactor large est traité hors de la boucle.
- **Avoid when — [Officiel]** Si le comportement n'est pas décidé ou si le test ne peut pas échouer pour la bonne raison.
- **Pitfalls et limites — [Alerte]** Tester chaque fonction interne produit une suite couplée. Préférer le seam existant le plus haut ; isoler seulement les frontières réellement externes.

Invocation Codex recommandée :

```text
Utilise /tdd pour construire ce comportement décidé : <comportement observable>.
Explore les seams existants, propose le seam le plus haut qui prouve le comportement et attends ma confirmation.
Avance par tranches verticales red-green, avec des mocks uniquement aux frontières externes ; n'ouvre aucune décision produit.
Termine lorsque tous les comportements convenus sont verts, puis recommande les checks complets et /code-review.
```

<a id="recettes-workflow"></a>

## Recettes copiables par workflow

Ces recettes utilisent les skills comme des étapes explicites. Si le harness Codex n'expose pas les slash commands, remplacer `/nom-du-skill` par « Utilise le skill `nom-du-skill` ».

<a id="recette-petite-feature"></a>

### Petite feature — une session de build

**Entrée :** comportement souhaité assez petit, dépôt et branche de base connus.
**Validation humaine :** compréhension partagée après grilling.
**Sortie :** un commit vertical reviewé, puis une PR prête à fusionner.

```text
1. Utilise /grill-with-docs sur cette petite feature : <description>.
   Explore le dépôt pour les faits et fais-moi décider les compromis.
   Confirme qu'elle tient dans une session.

2. Une fois la compréhension partagée, utilise /implement sur le plan décidé.
   Applique /tdd, exécute les checks ciblés puis complets et crée un commit cohérent.

3. Utilise /code-review sur <branche-de-base>...HEAD.
   Sépare Standards et Spec. Ne corrige rien avant sélection des findings.

4. Vérifie et traite les findings retenus, relance les checks, puis suis
   la checklist GitHub pour publier une PR prête à fusionner.
```

**[Alerte]** Si le grilling révèle plusieurs sessions ou plusieurs démonstrations indépendantes, basculer vers `/to-spec` puis `/to-tickets` avant d'implémenter.

<a id="recette-grande-feature"></a>

### Grande feature claire — plusieurs sessions

**Entrée :** direction produit claire, mais build trop large pour un contexte.
**Validation humaine :** seams, spec et liste de tickets approuvés.
**Sortie :** tickets verticaux livrés et review finale depuis le branch point.

```text
1. /grill-with-docs <idée>
2. /to-spec à partir de la conversation décidée ; confirmer les seams avant publication.
3. /to-tickets <URL complète de la spec> ; approuver liste, blockers et prefactoring.
4. Pour chaque ticket non bloqué, ouvrir un contexte frais :
   /implement <URL complète du ticket>
5. Fermer ou mettre à jour manuellement le ticket selon les règles du dépôt.
6. Après le dernier ticket, /code-review <branch-point>...HEAD.
7. Traiter les findings validés, vérifier la suite et publier la PR.
```

**[Recommandation]** Garder une tranche verticale verte à chaque commit. Si plusieurs tickets doivent cohabiter avant de devenir verts, la décomposition doit être rechallengée ou une branche d'intégration explicitement décidée.

<a id="recette-effort-flou"></a>

### Effort flou — carte de décisions

**Entrée :** objectif global connu, route d'implémentation inconnue et plusieurs sessions probables.
**Validation humaine :** toutes les décisions HITL de la frontier.
**Sortie :** carte vidée, puis spec exécutable.

```text
1. /wayfinder <objectif et contraintes>
2. Répéter tant que la frontier n'est pas vide :
   - /grilling pour une décision humaine ;
   - /prototype pour une question que la discussion ne tranche pas ;
   - /research pour un fait externe ;
   - task seulement pour débloquer une décision.
3. /to-spec <URL de la map résolue>
4. /to-tickets <URL de la spec>
5. /implement <URL du ticket> dans un contexte frais pour chaque ticket.
6. /code-review <branch-point>...HEAD, puis extension GitHub.
```

**[Alerte]** Une carte n'est pas une spec et une spec n'est pas une autorisation d'implémenter. Chaque passage de phase doit être explicite.

<a id="recette-bug"></a>

### Bug difficile confirmé

**Entrée :** symptôme confirmé et environnement reproductible.
**Validation humaine :** reproduction rouge, périmètre du fix et findings de review.
**Sortie :** cause prouvée, test de régression vert et PR ciblée.

```text
1. Utilise /diagnosing-bugs sur <symptôme>.
   Obtiens d'abord une commande ou un test rouge, minimise la reproduction,
   classe 3 à 5 hypothèses et n'instrumente qu'une variable à la fois.
2. Une fois la cause prouvée, utilise /implement pour le fix décidé.
   Conserve la reproduction comme test de régression.
3. /code-review <branche-de-base>...HEAD
4. Vérifie le correctif dans l'environnement concerné, puis publie la PR.
```

**[Alerte]** Si le « bug » est en réalité une ambiguïté sur le comportement attendu, revenir au grilling avant toute correction.

<a id="recette-dette-architecture"></a>

### Dette d'architecture reliée à un changement

**Entrée :** changement récurrent rendu difficile par l'architecture.
**Validation humaine :** candidat et changement cible sélectionnés.
**Sortie :** prefactoring borné puis feature plus simple à livrer.

```text
1. /improve-codebase-architecture sur les zones qui rendent <changement> difficile.
2. Choisir un seul candidat du rapport.
3. /grill-with-docs sur le prefactoring et le changement cible.
4. Petite portée : /implement.
   Grande portée : /to-spec → /to-tickets → /implement par ticket.
5. /code-review, checks complets et extension GitHub.
```

**[Recommandation]** Le prefactoring doit réduire une friction précise avant que la feature l'exploite. Une « amélioration générale » sans consommateur concret reste hors scope.

<a id="recette-reprise-session"></a>

### Reprendre dans une autre session

**Entrée :** changement de session, d'agent, de harness ou de personne.
**Validation humaine :** destination, références et secrets vérifiés.
**Sortie :** nouveau contexte autonome.

```text
1. /handoff en indiquant qui reprend et pourquoi.
2. Référencer les issues, specs, commits et diffs ; ne pas les recopier.
3. Retirer les secrets et noter les validations réellement exécutées.
4. Dans la nouvelle session, relire l'état Git/GitHub vivant avant de continuer.
```

<a id="extension-codex-github"></a>

## Extension Codex + GitHub : du commit à la PR prête

> **[Recommandation]** Cette section complète AI Hero. Elle ne doit pas être attribuée aux skills officiels.

<a id="github-branche-perimetre"></a>

### 1. Confirmer la branche et le périmètre

- Vérifier la branche courante, la branche de base distante et le worktree.
- Préserver les changements préexistants et exclure les fichiers sans rapport.
- Résoudre l'URL complète de l'issue et vérifier son titre avant l'implémentation.
- Si une branche doit être créée, partir de la branche de base à jour selon les règles du dépôt.

**Terminé si :** la branche, le fixed point de review, l'issue et les fichiers autorisés ne sont plus ambigus.

<a id="github-commits"></a>

### 2. Produire des commits cohérents

- Grouper une seule unité logique et inspecter le diff stagé.
- Suivre les conventions de commit du dépôt ; à défaut, préférer Conventional Commits.
- Inclure tests et documentation indispensables au comportement dans la même unité logique.
- Ne pas mélanger nettoyage opportuniste et feature.

**Terminé si :** chaque commit raconte une tranche reviewable et le diff cumulé correspond au scope décidé.

<a id="github-validation-locale"></a>

### 3. Valider localement

- Exécuter les tests ciblés pendant la boucle.
- Exécuter typecheck, lint et tests complets pertinents avant publication.
- Lancer le build si le changement touche compilation, bundling, routes, runtime ou configuration.
- Noter honnêtement tout contrôle impossible, avec sa raison.

**Terminé si :** les contrôles requis sont verts ou une limitation explicite empêche de prétendre que la PR est prête.

<a id="github-review"></a>

### 4. Effectuer une review indépendante

- Utiliser un fixed point commité : branche de base, branch point ou SHA.
- Séparer Standards et Spec.
- Vérifier chaque finding contre le code, les tests et l'exigence avant de le corriger.
- Relancer les contrôles affectés après correction et créer un commit cohérent.

**Terminé si :** chaque finding actionnable est corrigé ou rejeté avec preuve ; aucun finding n'est accepté par réflexe.

<a id="github-pull-request"></a>

### 5. Pousser et ouvrir la pull request

Exemple générique, à adapter au dépôt :

```bash
git push -u origin <branche>
gh pr create --base <branche-de-base> --title "<type>(<scope>): <description>" --body-file <fichier>
```

La description doit au minimum contenir :

```markdown
## Summary

Pourquoi ce changement existe et quel résultat il apporte.

## Changes

- Principales modifications de comportement.

## Validation

- Contrôles réellement exécutés et leurs résultats.

## Breaking changes

None
```

**[Recommandation]** Si la PR doit fermer une issue après merge, utiliser un mot-clé GitHub reconnu, par exemple `Closes #123`, et vérifier ensuite que GitHub affiche bien la relation de fermeture.

**Terminé si :** la PR cible la bonne branche, ne duplique pas une PR existante, décrit le diff réel et référence correctement l'issue.

<a id="github-ci-retours"></a>

### 6. Vérifier la CI et traiter les retours

- Attendre les checks requis et ouvrir les logs du premier échec actionnable.
- Corriger la cause, relancer localement le contrôle correspondant, committer et pousser.
- Pour chaque commentaire de review, distinguer question, préférence et finding actionnable.
- Demander une autorisation explicite avant de répondre ou résoudre des threads au nom de l'utilisateur.
- Après publication des corrections, vérifier l'état distant des checks et threads.

**Terminé si :** checks requis verts, retours actionnables traités, réponses publiées si autorisées et aucun thread important laissé implicitement de côté.

<a id="github-pr-prete"></a>

### Définition de « PR prête à fusionner »

Une PR est prête seulement si toutes les cases suivantes sont vraies :

- [ ] La branche de base et l'issue sont correctes.
- [ ] Le scope décidé est entièrement couvert et aucun changement étranger n'est inclus.
- [ ] Les critères d'acceptation sont observables dans les tests ou la validation documentée.
- [ ] Tests ciblés, typecheck, lint, suite pertinente et build requis sont verts.
- [ ] La review indépendante a utilisé un fixed point valide.
- [ ] Les findings retenus sont corrigés et revérifiés.
- [ ] La description de PR reflète le diff et les validations réelles.
- [ ] Les checks GitHub requis sont verts.
- [ ] Les retours actionnables sont traités et les threads autorisés sont résolus.
- [ ] Les breaking changes sont explicités ou indiqués comme absents.

**[Alerte]** « Prête à fusionner » ne signifie pas « approuvée » ni « fusionnée ». L'approbation humaine, le merge, la suppression de branche et la vérification post-merge sont hors périmètre.

<a id="limites-automatisation"></a>

## Ce que les skills ne font pas automatiquement

| Action                               | Statut                                              | Réponse opérationnelle                                                    |
| ------------------------------------ | --------------------------------------------------- | ------------------------------------------------------------------------- |
| Créer tous les labels GitHub         | **[Alerte]** Setup documente mais peut ne pas créer | Lister les labels distants, créer uniquement les absents, puis revérifier |
| Décider les compromis produit        | **[Officiel]** Décision humaine                     | Utiliser grilling/Wayfinder et attendre la réponse                        |
| Fermer ou cocher les tickets         | **[Alerte]** `/implement` ne le fait pas            | Mettre à jour manuellement après validation et publication                |
| Pousser et ouvrir une PR             | **[Alerte]** Hors Main Flow officiel                | Utiliser l'extension GitHub avec autorisation                             |
| Corriger tous les findings           | **[Officiel]** Findings = hypothèses                | Vérifier, sélectionner, corriger puis retester                            |
| Répondre/résoudre les threads GitHub | **[Alerte]** Mutation distante distincte            | Obtenir l'autorisation, publier d'abord les fixes, revérifier ensuite     |
| Merger la PR                         | **[Recommandation]** Hors périmètre                 | Laisser l'approbation et le merge au workflow du dépôt                    |

<a id="anti-patterns"></a>

## Anti-patterns rapides

- **[Alerte] Tout lancer systématiquement.** La chaîne est adaptative ; une petite feature n'a pas besoin de carte, spec et tickets.
- **[Alerte] Implémenter pendant le shaping.** Wayfinder, prototype et research produisent des réponses, pas le produit final.
- **[Alerte] Découper horizontalement.** « DB, puis API, puis UI » crée des tickets non démontrables ; viser des tracer bullets.
- **[Alerte] Utiliser `/implement` pour concevoir.** Toute décision ouverte retourne au grilling.
- **[Alerte] Reviewer un worktree non commité.** `/code-review` compare des commits ; créer un fixed point visible.
- **[Alerte] Croire un finding sans preuve.** Reproduire ou relire la règle avant de modifier.
- **[Alerte] Fermer automatiquement une issue.** Implémentation, publication et mutation du tracker sont des autorisations distinctes.
- **[Alerte] Conserver un prototype.** Sa valeur est la décision, pas son code.
- **[Alerte] Dupliquer les préférences dans les skills.** Garder les règles du dépôt dans ses instructions versionnées.
- **[Alerte] Perdre le contexte entre spec et tickets.** Continuer la conversation jusqu'à publication des tickets.

<a id="checklist-choix"></a>

## Checklist de choix en 30 secondes

1. **Je ne sais pas quel skill lancer** → `/ask-matt`.
2. **L'idée est négociable dans une session** → `/grill-with-docs` dans un dépôt, `/grill-me` hors dépôt.
3. **L'effort est flou et multi-session** → `/wayfinder`.
4. **La décision est prise, le build tient dans une session** → `/implement`.
5. **La décision est prise, le build nécessite plusieurs sessions** → `/to-spec`, puis `/to-tickets`.
6. **Le problème est un bug difficile confirmé** → `/diagnosing-bugs`.
7. **La réponse exige du code jetable** → `/prototype`.
8. **La réponse exige une source externe** → `/research`.
9. **La réponse appartient à une personne absente** → `/to-questionnaire`.
10. **Un diff commité existe** → `/code-review`.
11. **Le contexte change de propriétaire** → `/handoff`.
12. **La PR doit être publiée** → extension GitHub, puis checks et retours jusqu'à l'état prêt à fusionner.

<a id="inventaire-controle"></a>

## Inventaire de contrôle — 6 sections, 25 skills

| Section             | Skills                                                                                                   | Nombre |
| ------------------- | -------------------------------------------------------------------------------------------------------- | -----: |
| Getting Started     | `/setup-matt-pocock-skills`, `/ask-matt`                                                                 |      2 |
| The Main Flow       | `/grill-with-docs`, `/to-spec`, `/to-tickets`, `/implement`, `/code-review`                              |      5 |
| Shaping             | `/wayfinder`, `/prototype`, `/research`                                                                  |      3 |
| Upkeep              | `/improve-codebase-architecture`, `/diagnosing-bugs`, `/resolving-merge-conflicts`, `/triage`, `/wizard` |      5 |
| Productivity Skills | `/grill-me`, `/handoff`, `/to-questionnaire`, `/teach`, `/wait-what`, `/writing-for-agents`              |      6 |
| Reference Skills    | `/codebase-design`, `/domain-modeling`, `/grilling`, `/tdd`                                              |      4 |
| **Total**           |                                                                                                          | **25** |

<a id="maintenance-guide"></a>

## Maintenance du guide

**[Recommandation]** À chaque mise à jour du catalogue :

1. comparer l'[index officiel](https://www.aihero.dev/skills) avec l'inventaire ci-dessus ;
2. vérifier les noms, sections, dépendances et liens des 25 fiches ;
3. relire les pages changées plutôt que de prolonger une ancienne synthèse ;
4. mettre à jour la date de vérification et l'alerte de version ;
5. conserver la séparation entre comportement officiel, synthèse et adaptation GitHub ;
6. retester les cinq routes principales et le rendu Mermaid.

**Critère de complétion :** le lecteur peut choisir sa route, lancer le prochain skill, reconnaître sa sortie réussie et poursuivre jusqu'à une PR prête à fusionner sans consulter une autre synthèse.
