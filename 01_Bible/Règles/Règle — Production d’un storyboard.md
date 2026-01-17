## Règle — Production d’un storyboard (livrable image)

### Définition
Un **storyboard** est un livrable **visuel uniquement** : une **série de photos** assemblées en **planche(s)**.  
Il ne doit **jamais** être produit sous forme de texte.

### Portée
- **Storyboard = au niveau chapitre** (un “lot storyboard” rattaché au chapitre).
- Le storyboard doit couvrir les scènes du chapitre selon la règle : **1 planche par scène**.

### Contraintes de contenu
- Le storyboard est constitué de **photos** (rendu photoréaliste “cinéma”).
- **Aucun texte visible** sur les images : 
	- les noms de chapitre ou de scène ne doivent pas apparaître sur le storyboard.
	- Pas de bulles de dialogue.

### Profil de rendu
- **Profil par défaut :** A (Nominal — Photo cinéma HQ)
- Les contraintes qualité/style suivent : [[Règle — Profils de rendu visuel]]
- **Override ponctuel autorisé :** `[rendu=A]` ou `[rendu=B]` (ne s’applique qu’à la demande courante)

### Contraintes de qualité (images)
- **Si la demande concerne un storyboard** : ajouter des **marges blanches de 5px** entre chaque image/vignette de la planche.

### Sortie attendue (format & fichiers)
- **Format :** fichier(s) image **`.png`**.
- **Emplacement :** `03_Assets/Storyboards/CHxx/`
- **Nom :**
  - si une seule planche : `sb_CHxx_board.png`
  - si plusieurs planches : `sb_CHxx_board_01.png`, `sb_CHxx_board_02.png`, etc.
- **Livraison :** fournir un **fichier `.png` téléchargeable** au **nom normalisé**.