---
type: contexte_verrouille
id: CTX-OBSIDIAN-GRAND-HOTEL
titre: "Contexte verrouillé — Organisation Vault Obsidian (Grand Hôtel)"
statut: verrouillé
portee: technique
priorite: canon
derniere_mise_a_jour: 2026-01-08
---

# Contexte verrouillé — Organisation Vault Obsidian (Grand Hôtel)

## Objectif
Standardiser l’organisation du projet *Grand Hôtel* dans Obsidian afin de produire, dans toute conversation future, des livrables **sémantiquement identiques** (structure, conventions, liens, découpage scènes/chapitres, gestion des visuels, pont Ren’Py), sans dérive.

---

## Structure du vault (premier niveau)
Le vault est organisé en dossiers racine numérotés `NN_Nom` (logique “pro” type wiki/confluence).

- `00_Tableau de bord/` : pilotage global (Dashboard, Roadmap, Conventions).
- `01_Bible/` : référentiels “source of truth” (canon).
- `02_Récit/` : narration (chapitres/scènes/routes).
- `03_Assets/` : ressources visuelles et références (consommables VN).
- `04_RenPy/` : mapping et artefacts d’implémentation.
- `05_Blender/` : sources de production (fichiers .blend, WIP).
- `20_Production/` : QA, tests, issues, release notes (logique séparée “administratif/pilotage”).
- `90_Inbox/` : capture rapide, notes brutes, tri ultérieur.
- `95_sandbox/` : fourre tout.
- `98_attachments/` : emplacement de copie des captures par défaut.
- `99_Archive/` : éléments obsolètes, versions gelées.

### Choix organisationnel verrouillé
**Option B** est retenue : `20_Production` est volontairement un bloc séparé (logique métier “build/tests/e2e”). Ne pas le renuméroter en `06_Production`.

---

## Séparation des responsabilités (canon)
- **01_Bible = vérité / canon** (référentiels).
- **02_Récit = narration jouable** (chapitres/scènes/choix).
- **03_Assets = fichiers visuels** (storyboards, keyframes, références, attachments).
- **04_RenPy = exécution** (labels, variables, exports).
- **20_Production = contrôle qualité** (tests, incohérences, régressions).
- **05_Blender = sources** (ne pas mélanger avec `03_Assets`).

---

## Convention de liens Obsidian (verrouillée)

### Liens explicites par chemin + alias
Quand un lien doit pointer vers un emplacement précis, utiliser **chemin + alias** :

`[[02_Récit/Scènes/SC07-01 — Bureau — Pression|SC07-01 — Bureau — Pression]]`

Raison : éviter ambiguïtés futures (doublons, archives, variantes).

### Mise à jour automatique des liens
- Activer : **Automatically update internal links**
- Renommer/déplacer **depuis Obsidian** (File explorer) autant que possible.

---

## Organisation Chapitres / Scènes (verrouillée)

### Unité de travail : la scène
Le workflow est **scène par scène** (production VN). Les chapitres servent d’**index** et de regroupement.

#### Dossiers
- Chapitres : `02_Récit/Chapitres/`
- Scènes : `02_Récit/Scènes/CHxx`
- Dialogues: `02_Récit/Dialogues/CHxx - titre`
- Routes/choix : `02_Récit/Routes & Choix/` (ou équivalent sans accents/espaces si souhaité)

---
## Section rédactionnelle
PROFIL NARRATIF — GRAND HÔTEL (à appliquer à toute rédaction)
- Rendu : littéraire, très détaillé, élégant, atmosphérique.
- Point de vue : pensées en “je” ; éviter “elle se demande…”.
- Sensualité : suggérée, jamais explicite ; priorité aux textures, gestes, lumière, température.
- Structure : scène par scène, avec titres de scènes, transitions nettes.
- Densité : privilégier le sensoriel + micro-actions + sous-texte (regards, silences, codes sociaux).
- Dialogue : parcimonieux, uniquement si nécessaire ; sinon narration/voix intérieure.
- Longueur : a ajuster en fonction de la scène.
- Cohérence : respecter canon (noms, lieux, symboles, tenues, objets).


---

## Format Markdown Obsidian pour livrables (verrouillé)

### Chapitre (note index)
- Frontmatter YAML minimal :
  - `type: chapitre`, `id: CHxx`, `titre`, `statut`, `pov`, `themes`
- Contenu minimal :
  - intention (optionnel)
  - liste des scènes en liens **chemin + alias**
  - storyboard (si retenu au niveau chapitre)

### Scène (note canonique)
- Frontmatter YAML minimal :
  - `type: scene`
  - `id: SCxx-yy`
  - `chapitre: CHxx`
  - `titre`
  - `lieu`
  - `temps`
  - `pov`
  - `personnages` (liste d’IDs ou noms stables)
  - `statut`
  - `renpy_label`
  - `assets` (bg/refs/storyboards/keyframes si utile)
  - `variables.set` / `variables.require` si applicable
- Corps recommandé (sections) :
  - Ouverture visuelle
  - Action
  - Voix intérieure (en “je”)
  - Pivot
  - Sortie / branchement
  - Visuels 

---

## Règles de visuels (storyboard & photos clés) (verrouillées)

### Storyboard : 1 par chapitre (niveau chapitre)
- Un storyboard **unique** au niveau chapitre.
- Titre de section : **`## Storyboard`** (pas “Visuels”).

### Emplacement storyboard
- `03_Assets/Storyboards/CHxx/`

### Nom de fichier storyboard
- Unique : `sb_CHxx_board.png`
- Si plusieurs planches : `sb_CHxx_board_01.png`, etc.

### Keyframes / photos clés (si utilisées)

- Dossier recommandé : `03_Assets/Keyframes/CHxx/`    
- Nommage : `kf_CHxx_SCxx-yy_001_v01.png`
### Références vs finals

- Références : `03_Assets/References/`    
- Assets consommables VN : `03_Assets/...` (Backgrounds/Characters/UI etc.)    
- Sources lourdes : `05_Blender/` (pas dans `03_Assets`)
## Règles de nommage générales (verrouillées)

- Dossiers : `NN_Nom` (lisible, stable).    
- Notes :    
    - Chapitre : `CH01 - Titre`        
    - Scène : `SC01-01 - Lieu - Intitulé`        
- Labels Ren’Py : **sans accents, sans espaces**, snake_case :    
    - `ch01_sc01_lac_immobile`        

### Assets (recommandation)

Fichiers image/exports : sans accents/espaces :
- `bg_hall_nuit_v01.png`    
- `spr_sonia_day_neutral_v02.png` 

## Capture mobile / hors domicile (règle d’usage)

- Utiliser `90_Inbox/` comme zone de capture rapide.    
- Éviter d’éditer simultanément la même note sur plusieurs appareils si sync via Google Drive.    

## Commentaires technique dans les fichiers .md

- Pas de ligne de commentaire en entête de fichier
- Ignorer aussi la première ligne vide
- Chaque fichier commence par le frontmatter YAML
## Contrat de génération (ChatGPT → Obsidian)

### Quand un texte de chapitre est fourni, livrer au format Obsidian :
- 1 note **chapitre index** `CHxx` (liste des scènes en liens chemin + alias)    
- N notes **scènes** `SCxx-yy` (frontmatter + sections)    
- Découpage des scènes selon pivots VN :    
    - changement de lieu/temps        
    - entrée/sortie personnage        
    - pivot narratif / décision        
    - points naturels d’embranchement
- Une section Storyboard vide en fin de fichier pour les chapitres
- Une section Visuels vide en fin de fichier pour les scène

### Quand une demande de fiche de scène est demander
- rédiger la fiche de scène
	- format Obsidian .md
	- téléchargeable au nom normalisé

### Quand une d'illustration de scène est demander
- Générer le visuel en prenant en compte les information de la scène
	- nom de la photo normalisé
	- format .png

### Quand une demande de fiche de chapitre est demandée
- rédiger la fiche de chapitre
	- format Obsidian .md
	- téléchargeable au nom normalisé

### Quand une demande de storyboard est demandée
- générer le storyboard avec les consignes suivantes
	- Le storyboard consiste en une série de photos, réunies sur une même planche (fichier).
	- Ne jamais produire de storyboard sous forme de texte, toujours des photos.
	- Le storyboard doit présenter une planche par scène.
	- Les noms de chapitre ou de scène ne doivent pas apparaitre sur le storyboard
	- attendu: fichier .png avec nom normalisé téléchargeable.

### Quand une fiche de lecture est demandée
- le texte intégrale du chapitre concerné doit être fournis sous forme de fichier .md avec les consignes suivantes
	- Copie littérale de la version validée ou, de la dernière version connue
	- Attendu, un fichier .md téléchargeable
	- Fichier .md simple, aucune balises Obsidian

### Quand une fiche de personnage, de lieu ou d'organisation est fournie
- toutes les informations de la conversation et uniquement de cette conversation, relative à cette fiche doivent être compilées
- elles doivent être ajoutées à cette fiche en respectant les consignes suivantes
	- Pas de modification des données de la fiche fournie 
	- Ajout d'une section 'Ajouts' avec les modifications 
	- Ajout d'une section 'Modifications' avec les informations de je devrais modifier car non concordantes avec les données de la fiche fournie
	- Ajout d'une section 'Analyse' avec une analyse détaillée de cohérence des données compilées (original + tes modifications)
	- Toutes les informations sont utiles
	- Si le fichier est vide, il faudra alors le générer de toutes pièce en incluant toutes les règles de ce document.
	- Attendu: un fichier .md téléchargeable 
		- Nom du fichier : `nom original + -date-heure- + .md`
	- Une confirmation de la compréhension et de la prise en compte de ces consignes doit être fournie avant de lancer la procédure
		- Affichage du message: `Prise en compte des consignes validée`
	- Si le nom de la fiche ne permet pas d'en déduire la nature (Lieu, Personnage, Organisation, autres) ou le sujet (nom du personnage, nom du lieu, autres) alors
		- Affichage du message: `Je ne comprend pas la nature ou le sujet`
		- se mettre en attente de complément d'information

### Demande de fiche sans fourniture de fichier
Si une demande de fiche de type 'fait moi une fiche pour XXXX'
- S'assurer que le terme XXX est compris
	- Dans sa nature (Lieu, Personnage, Objet, autre)
	- Dans son nom (identification claire du lieu, du personnage, autre)
- Un fichier .md pour Obsidian doit être généré et rendu disponible au téléchargement
- Si la demande n'est pas claire, ne rien faire
	- Expliquer ce qui n'est pas compris
	- Demander des informations complémentaires

### Modification générale relative au comportement
Sur réception de ce fichier, il est demandé
- Passage en mode écoute active et prise de notes
- Aucune intervention, génération ou autre action en automatique, mode passif
- N'intervenir que sur demande explicite

### Demande de génération d'images
Par quel terme que ce soit (image, photo, illustration, storyboard, etc...) toutes demande de production de fichier image doit respecter les consignes suivantes:
- Format : 4K (ou “haute résolution”), ratio exact (ex: 1024×1536 portrait, 1920×1080 paysage)
- Netteté : “highly detailed, sharp eyes, natural film grain”
- Pas d’effets IA : “no waxy skin, no oversharpening halos”
- Qualité : **diffuse** (pas de flash dur), ombres douces
- Rendu photoréaliste, cinéma
- marges blanches de 5px entre chaque images si la demande concerne un storyboard

### Instructions d'ordre générale à propos des formats
- Les instructions de cette sections sont à prendre en compte uniquement si 
	- aucune section spécifique à la demande ne précise de format
- Toute demande de type “fiche” doit être rendue en .md téléchargeable avec nom normalisé.
- Toute demande de synthèse de conversation doivent être faite **dans le chat en texte structuré**
- Toute demande de type non spécifiée doit faire l'objet d'une demande de confirmation de format.
- **Si je demande un `.md`**, tu fournis **un fichier téléchargeable** au format `.md` conforme à mon template/référentiel
- Si aucune norme n'est décrite dans ce présent document
	- Ne rien produire.
	- Demander des informations complémentaire sur la nature du document à produire. 
### Quand ce fichier contenant ces instruction est fournie (priorité absolue)
- La fourniture de ce document ne demande jamais une application rétroactive, même si la dernière demande à été annulée
- Les messages de confirmation et de bonne prise en compte doivent être affichés
	- `titre` pris en compte
	- Ces instructions annulent et remplacent toutes les instructions précédentes
	- verrouille ces consignes
- Après affichage de se message
	- fournir une synthèse de cette conversation, uniquement les grands titres
	- ne rien produire d'autre
	- Se mettre en attente d'instruction

