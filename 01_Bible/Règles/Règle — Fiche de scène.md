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