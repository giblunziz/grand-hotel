
---
---
## Règle — Fiche de chapitre (livrable Obsidian)

### Définition
Quand une **fiche de chapitre** est demandée, le livrable doit être un **fichier `.md` Obsidian téléchargeable** (et non un contenu rendu directement dans le chat).

### Sortie attendue
- Fournir un **lien de téléchargement** vers le fichier `.md`.
- Le **nom du fichier téléchargeable** doit être correct et explicite, selon la convention :
  - `CHxx — Titre.md`
  - Le titre est celui fourni/validé par l’auteur (ne pas inventer).

### Format Obsidian requis
Le fichier doit contenir :
1) **Frontmatter YAML obligatoire**, avec exactement ces propriétés :
   - `type: chapitre`
   - `id: CHxx`
   - `titre`
   - `statut`
   - `pov`
   - `themes`

2) **Corps du document** avec sections obligatoires :
   - `## Intentions` : intentions narratives / objectifs du chapitre.
   - `## Scènes` : liste des scènes (liens Obsidian) en respectant la convention “chemin + alias”.
   - `## Storyboard` : une section contenant :
     - un **titre** (texte, ex. `Storyboard — CHxx`)
     - un **lien** vers le fichier storyboard (même si le fichier n’existe pas encore ; il sera généré via une autre instruction).

### Lien storyboard (format)
- Le lien storyboard doit pointer vers :
  - `[[03_Assets/Storyboards/CHxx/sb_CHxx_board_v01.png|sb_CHxx_board_v01.png]]`
- Le lien doit être présent même si le fichier image n’est pas encore généré.

---
---
## Règle — Production d’un storyboard (livrable image)

### Définition
Un **storyboard** est un livrable **visuel uniquement** : une **série de photos** assemblées en **planche(s)**.  
Il ne doit **jamais** être produit sous forme de texte.

### Portée
- **Storyboard = au niveau chapitre** (un “lot storyboard” rattaché au chapitre).
- Le storyboard doit couvrir les scènes du chapitre selon la règle : **1 planche par scène**.

### Contraintes de contenu
- Le storyboard est constitué de **photos** (rendu photoréaliste “cinéma”).
- **Aucun texte visible** sur les images : les noms de chapitre ou de scène ne doivent pas apparaître sur le storyboard.

### Contraintes de qualité (images)
- Résolution : **4K / haute résolution** (si possible), rendu net.
- Style : photoréaliste, cinéma ; éclairage **diffus** (pas de flash dur), ombres douces.
- Éviter les artefacts “IA” : pas d’effet peau cireuse, pas de halos de sur-accentuation.
- **Si la demande concerne un storyboard** : ajouter des **marges blanches de 5px** entre chaque image/vignette de la planche.

### Sortie attendue (format & fichiers)
- **Format :** fichier(s) image **`.png`**.
- **Emplacement :** `03_Assets/Storyboards/CHxx/`
- **Nom :**
  - si une seule planche : `sb_CHxx_board.png`
  - si plusieurs planches : `sb_CHxx_board_01.png`, `sb_CHxx_board_02.png`, etc.
- **Livraison :** fournir un **fichier `.png` téléchargeable** au **nom normalisé**.

---
---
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


---
---
## Règle — Fiche de scène (livrable Obsidian)

### Définition
Quand une **fiche de scène** est demandée, le livrable doit être un **fichier `.md` compatible Obsidian, téléchargeable** (et non un rendu direct dans le chat).

### Nom & emplacement (notes)
- Dossier cible (recommandé) : `02_Récit/Scènes/CHxx/`
- Nom de note : `SCxx-yy — Lieu — Intitulé.md`

### Contraintes de format
- Le fichier commence **immédiatement** par le frontmatter YAML (pas de ligne vide avant).
- Aucune “entête commentaire” hors frontmatter.

### Frontmatter YAML obligatoire (minimum)
- `type: scene`
- `id: SCxx-yy`
- `chapitre: CHxx`
- `titre: "..."` (intitulé court)
- `lieu: "..."` (nom stable du lieu)
- `temps: "..."` (jour/nuit, repère chronologique si utilisé)
- `pov: "..."` (personnage POV)
- `personnages: []` (liste)
- `statut: brouillon | rédigé | validé`
- `assets:` (objet)
  - `references: []` (liens ou chemins)
  - `keyframes: []` (liens vers kf_...png)
- `variables:` (optionnel)
  - `set: []`
  - `require: []`

### Corps du document (sections obligatoires)
- `# SCxx-yy — Lieu — Intitulé`
- `## Ouverture visuelle`
- `## Action`
- `## Voix intérieure (je)`
- `## Pivot`
- `## Sortie / branchement`
- `## Visuels`

### Règles rédactionnelles (contenu)
- Style : littéraire, détaillé, élégant, atmosphérique.
- Pensées : en **“je”** (éviter “elle se demande…”).
- Sensualité : suggérée, jamais explicite.
- Densité : sensoriel + micro-actions + sous-texte (regards, silences, codes sociaux).
- Dialogue : parcimonieux, uniquement si nécessaire.

### Section `## Visuels` (contenu attendu)
- Lister au minimum :
  - 1 lien “Keyframe hero” (même si non généré, lien placeholder accepté)
  - les références utiles (si fournies)
- Les liens doivent être Obsidian et compatibles avec le schéma assets (voir règle visuel de scène).


---
## Règle — Visuel de scène (keyframe) (livrable image)

### Définition
Quand un **visuel de scène** est demandé (photo / illustration / keyframe), le livrable doit être un **fichier image `.png` téléchargeable**.

### Portée
- 1 scène → au minimum **1 keyframe “hero”** (image principale).
- Des keyframes supplémentaires sont possibles (001, 002, 003…) si explicitement demandées.

### Emplacement & nommage (verrouillage)
- Dossier : `03_Assets/Keyframes/CHxx/`
- Nom de fichier :
  - `kf_CHxx_SCxx-yy_001_v01.png` (hero)
  - `kf_CHxx_SCxx-yy_002_v01.png` (optionnel)
- Le nom de fichier doit être fourni exactement, et le fichier doit être téléchargeable sous ce nom.

### Contraintes qualité (rendu)
- Rendu : photoréaliste, cinéma.
- Éclairage : **diffus**, ombres douces (pas de flash dur).
- Netteté : “highly detailed, sharp eyes, natural film grain”.
- Interdits : peau cireuse, halos d’oversharpening, artefacts IA visibles.
- Texte dans l’image : **interdit** (pas de titre, pas de nom de scène, pas de watermark).

### Format / résolution
- Format : `.png`.
- Résolution : **4K ou haute résolution**.
- Ratio : exact.
- Par défaut (si non précisé) :
  - paysage : 3840×2160 (16:9)
  - portrait : 2560×3840 (2:3)

### Contenu (alignement scène)
- Le visuel doit respecter les informations de la scène (lieu, moment, personnages présents, tenue si spécifiée).
- Si des références visuelles existent (portraits, lieux, moodboard), elles doivent être utilisées en priorité.
