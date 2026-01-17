---
type: regle
id: REGLE-EXPORT-SESSION
titre: Règle — Export de session
statut: validé
version: v02.1
---


# Règle — Export de session

## Usage

Synchronisation du Vault Obsidian

## Déclencheur

Commande explicite : `export session` ou `synchronisation vault`

## Contenu de l'archive

- Tous les fichiers **créés** durant la session
- Tous les fichiers **modifiés** durant la session (version finale uniquement)
- Mode « annule et remplace » : fichiers complets, noms identiques aux originaux

## Noms des fichiers
Lors de la génération de nouveaux fichiers
- Analyse de chapitre --> `Analyse - CHxx`
Les nouveaux fichiers de types connus (Chapitre, Personnage, Lieux, etc...) doivent respecter le format du Vault.
Si un type/nature de fichier n'est pas connu, interrompre la procédure en cours et demander/proposer une règle de nommage à inclure dans cette section.

## Procédure

### 1. Liste de contrôle (avant export)

Afficher un récapitulatif structuré :

|Action|Fichier|Statut|
|---|---|---|
|Créé|`Personnage — X.md`|À inclure|
|Modifié|`CH06 — Le Grand Chêne.md`|À inclure|
|...|...|...|

### 2. Confirmation

- Attendre validation explicite (`ok`, `confirme`, ou corrections)
- Ne pas générer l'archive avant confirmation

### 3. Constitution du fichier ZIP (bible)
Lors de l'export ZIP, router les fichiers associés à la bible selon leur préfixe : 
- ``Lieu - *.md`` → 01_Bible/Lieux/ 
- ``Objet - *.md`` → 01_Bible/Objets/ 
- ``Organisation - *.md`` → 01_Bible/Organisations/ 
- ``Personnage - *.md`` → 01_Bible/Personnages/ 
- ``Règle - *.md`` → 01_Bible/Règles/ 

### 4. Constitution du fichier ZIP (Rédaction)
Lors de l'export ZIP, router les fichiers associés à la rédaction selon leur préfixe : 
- ``Chapitre - *.md`` → 02_Récit/Chapitres/ 
- ``CHxx - *.md`` → 02_Récit/Dialogues/ 
- ``Lisible - *.md`` → 02_Récit/Lisibles/
- ``Interlude *.md`` → 02_Récit/Interludes/
- ``Analyse*.md`` → 10_Controles/Analyses/
-

### 5. Génération
- Archive `.zip` téléchargeable
- Arborescence reproduisant celle du Vault
- Les noms de fichiers ainsi que les noms de répertoires doivent être conformes UTF-8
- Nom : `EXPORT_SESSION_<AAAA-MM-JJ>.zip`

## Mise à jour de fichiers existants (via interface Claude)

- Après « Ajouter au projet », **supprimer l'ancienne version** du fichier dans l'interface
- Ne pas laisser cohabiter deux fichiers de même nom avec des contenus différents
- Risque si doublon : ambiguïté sur la version canon, lecture de l'ancienne version par Claude

## Contraintes

- Pas de marqueurs techniques (citations, turn, etc.)
- Frontmatter YAML conforme aux règles projet
- Fichiers prêts à l'import direct dans Obsidian