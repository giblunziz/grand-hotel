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

### Profil de rendu
- **Profil par défaut :** A (Nominal — Photo cinéma HQ)
- Les contraintes qualité/style suivent : [[Règle — Profils de rendu visuel]]
- **Override ponctuel autorisé :** `[rendu=A]` ou `[rendu=B]` (ne s’applique qu’à la demande courante)

### Contenu (alignement scène)
- Le visuel doit respecter les informations de la scène (lieu, moment, personnages présents, tenue si spécifiée).
- Si des références visuelles existent (portraits, lieux, moodboard), elles doivent être utilisées en priorité.
- exception faite de visuel représentant un document, aucun texte additionnel ne doit être ajouté au visuel
	- les noms de chapitre ou de scène ne doivent pas apparaître sur le storyboard.
	- Pas de bulles de dialogue.