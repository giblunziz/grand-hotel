## Règle — Analyse de script (scénario) (livrable Obsidian)

### Définition
Quand une **analyse de script/scénario** est demandée, le livrable doit être un **fichier `.md` compatible Obsidian, téléchargeable** (et non un contenu rendu directement dans le chat).

### Sortie attendue
- Fournir un **lien de téléchargement** vers le fichier `.md`.
- Le **nom du fichier téléchargeable** doit être correct et explicite, selon la convention :
  - `ANALYSE — CHxx — Titre.md` (si l’analyse porte sur un chapitre)
  - `ANALYSE — Script — <Nom>.md` (si l’analyse porte sur un ensemble / arc)
- Le titre est celui fourni/validé par l’auteur (ne pas inventer).

### Format Obsidian requis
Le fichier doit contenir :

1) **Frontmatter YAML obligatoire** avec au minimum :
   - `type: analyse_script`
   - `id: ANALYSE-...` (identifiant unique)
   - `cible: CHxx` ou `cible: Script` (selon le périmètre)
   - `titre`
   - `statut` (ex. `brouillon`, `validé`)
   - `version` (ex. `v01`)

2) **Corps du document** avec sections minimales obligatoires :
   - `## Analyse globale`
   - `## Analyse émotionnelle`
   - `## Détection d'incohérence`
   - `## Préconisations`
   - `## Impacts référentiel (Obsidian / canon)`

---

## Exigences de contenu par section

### `## Analyse globale`
- Résumer la structure du script : progression, pivots, révélations, enjeux.
- Identifier le rôle fonctionnel des scènes (ex. exposition, tension, pivot, retombée).
- Mettre en évidence les thèmes dominants et la cohérence avec la tonalité globale.

### `## Analyse émotionnelle`
- Cartographier l’arc émotionnel principal (par personnage clé) :
  - état initial → montée → bascule → état final (sur le périmètre analysé)
- Qualifier la tension (ex. menace, désir, contrôle, vulnérabilité) et ses déclencheurs.
- Repérer les “pics” émotionnels et les zones plates (si présentes).

### `## Détection d'incohérence`
- Lister incohérences **et** ambiguïtés, classées par type :
  - continuité (temps, lieux, accessoires, tenues)
  - logique (causalité, motivation, plausibilité)
  - canon (faits verrouillés, symboles, règles d’univers)
  - voix/style (POV, “je” intérieur, registre)
- Pour chaque point : indiquer l’endroit concerné (scène / passage) et le risque (impact).

### `## Préconisations`
- Proposer des corrections **actionnables** (non théoriques) :
  - ajustements de scène, d’ordre, de transition, d’information révélée
  - renforcement d’un motif/symbole
  - recommandations de mise en scène VN (rythme, focus, découpage)
- Prioriser les recommandations :
  - **P0** (bloquant canon/cohérence)
  - **P1** (amélioration forte)
  - **P2** (polish)

### `## Impacts référentiel (Obsidian / canon)`
Objectif : produire une checklist directement exploitable pour la synchronisation Obsidian.
- **Personnages (delta)**
- **Lieux (delta)**
- **Objets/Indices (delta)**
- **Relations (delta)**
- **Tenues (delta)**
- **Variables/Flags (delta)**

---

## Contraintes de style (compatibilité projet)
- Analyse factuelle, structurée, orientée production.
- Ne pas “réécrire” le script sauf demande explicite : l’objectif est l’analyse et la recommandation.
- Respecter le canon (noms, symboles, règles) tel que fourni sur le périmètre analysé.

## Règle de non-ambiguïté (périmètre)
Si le périmètre n’est pas explicite, considérer par défaut :
- **cible = chapitre** si un chapitre complet est fourni,
- **cible = scènes listées** si l’auteur fournit un sous-ensemble de scènes.

---

## Interdiction de marqueurs techniques de citation (livrable propre)
Dans tout fichier `.md` téléchargeable (Obsidian), il est **interdit** d’inclure des marqueurs techniques de citation ou d’outillage (ex. ``, `turn…`, etc.).

### Traçabilité optionnelle (sans marqueurs)
Si une trace de source est nécessaire, utiliser uniquement des champs simples dans le frontmatter, par exemple :
- `source_note: "CHxx — Titre (import)"`
- `source_file: "NomDuFichier.md"`
sans aucun marqueur technique.
