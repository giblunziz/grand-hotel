---
type: regle
id: REGLE-RECIT
titre: "Règle — Récit"
statut: validé
version: v01
---

# Règle — Récit (chapitre complet, non-Obsidian)

## Définition
Quand un **chapitre complet** est demandé au format “récit” (lecture continue), le livrable doit être un **fichier `.md` téléchargeable** destiné à la lecture, **sans marqueurs Obsidian** (pas de liens `[[...]]`, pas de frontmatter YAML, pas de tags, pas de Dataview).

Objectif : disposer d’une version “propre” du chapitre, lisible et exportable, indépendamment de l’organisation scène-par-scène.

## Sortie attendue
- Fournir un **lien de téléchargement** vers le fichier `.md`.
- Le **nom du fichier** doit respecter la convention :
  - `RECIT - CHxx - Titre du chapitre.md`
- Aucun suffixe technique (pas de “v01”, pas d’ID) sauf demande explicite.

## Format Markdown requis (structure)
Le fichier doit être formaté ainsi :

- Première ligne : `# CHxx - Titre du chapitre`
- Chaque scène :
  - `## Scène N — Nom de la scène` (ou le nom fourni par l’auteur)
  - puis le **contenu littéraire intégral** de la scène (paragraphes libres)

Exemple de squelette :
- `# CH06 - Le Grand Chêne`
- `## Scène 1 — ...`
  - texte
- `## Scène 2 — ...`
  - texte

## Contraintes de contenu
- Le texte doit être **intégral** (aucun résumé, aucune coupe), sauf demande explicite.
- La narration et le style respectent la **Règle — Registre rédactionnel** en vigueur.
- Les dialogues (si présents) doivent rester tels que fournis/validés par l’auteur, sauf demande explicite de réécriture.

## Contraintes d’exclusion (propreté du livrable)
Le fichier ne doit contenir **aucun** des éléments suivants :
- frontmatter YAML (`--- ... ---`)
- liens Obsidian (`[[...]]`)
- tags (`#tag`)
- champs Dataview (`::`)
- marqueurs techniques d’outillage ou de citation (ex. `...`, `turn...`, etc.)

## Règle de non-ambiguïté (périmètre)
Si l’auteur fournit :
- un chapitre complet : produire un fichier unique “Récit”.
- un ensemble de scènes isolées : produire un fichier unique “Récit” avec uniquement ces scènes, dans l’ordre fourni.
