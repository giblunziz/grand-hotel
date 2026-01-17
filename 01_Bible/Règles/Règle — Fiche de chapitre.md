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
