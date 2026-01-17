---
type: règle
id: REGLE-FICHE-PERSONNAGE
nom: "Template de fiche personnage"
statut: canon
---

# Règle — Fiche de personnage

## Usage

Ce template sert de base pour la création de fiches personnages au format Obsidian. Les sections sont modulaires : supprimer ce qui n'est pas pertinent pour le personnage concerné.

---

## Template

```markdown
---
type: personnage
id: PERS-[IDENTIFIANT]
nom: "[Nom complet]"
alias:
  - "[Alias 1]"
role: "[Rôle narratif]"
age: [X] ans
statut: [brouillon / canon / validé]
premiere_apparition: "[Chapitre ou À définir]"
liens:
  - "[[01_Bible/Personnages/Personnage — X|X]]"
  - "[[01_Bible/Organisations/Organisation — Le Cercle|Le Cercle]]"
interludes:
  - partenaire: "[[01_Bible/Personnages/Personnage — X|X]]"
    lieu: "[Lieu de l'interlude]"
    document: "[[02_Récits/Interludes/Interlude - Lieu - Perso1 - Perso2|Titre]]"
    statut: [canon / à rédiger / draft / à réviser]
---

# Personnage — [Nom complet]

## Identité

- **Nom complet** : 
- **Âge** : 
- **Date de naissance** : [si pertinent]
- **Profession / Fonction** : 
- **Statut social** : 

## Statut au Cercle

- **Rang** : [1-5] ([Phase lunaire] — [X] rempli)
- **Tatouage** : [Emplacement]
- **Introduction** : [Par qui / circonstances]
- **Loyauté** : [Camp / principe]

## Description physique (canon)

- **Taille** : 
- **Silhouette** : 
- **Cheveux** : 
- **Yeux** : 
- **Traits distinctifs** : 

## Apparence et présence (canon visuel)

- **Allure générale** : 
- **Gestuelle** : 
- **Regard** : 

## Tenues et accessoires (canons)

### Tenue type
- **Vêtements** : 
- **Chaussures** : 
- **Style** : 

### Dessous
- [Si pertinent]

### Accessoires
- **Bijoux** : 
- **Parfum** : 
- **Autres** : 

## Profil psychologique

### Structure de base
[Principe de fonctionnement du personnage]

### Façade
- 
- 

### Réalité
- 
- 

### Rapport au désir
[Si pertinent]

### Rapport au pouvoir

### Rapport à la justice / aux règles

### Faille potentielle

### Mode opératoire
- 
- 

## Rôle professionnel / social

- **Fonction** : 
- **Lieu d'exercice** : 
- **Réputation** : 
- **Style** : 

## Au Cercle

- [Comportement, positionnement]

## Relations

### [Personnage 1] (Rang X)
- **Lien** : 
- **Nature** : 
- **Historique** : 

### [Personnage 2] (Rang X)
- **Lien** : 
- **Nature** : 
- **Historique** : 

## Ce qui la/le fait basculer

- 
- 

## Potentiel narratif

- 
- 

## Vie privée

- **Situation** : 
- **Historique** : 

## Portrait visuel

> Référence canonique : [description courte ou lien image]

## Points à définir

? 
? 

---

## Canons et verrouillages

✔ 
✔ 
✔ 

---

**Status** : [Brouillon / Canon VXX / Canon VXX validé]
```

---

## Notes d'utilisation

### Sections obligatoires
- Frontmatter (type, id, nom, statut)
- Identité
- Description physique
- Profil psychologique (au moins structure de base)
- Canons et verrouillages
- Status

### Sections conditionnelles
- **Statut au Cercle** : uniquement si membre ou lié au Cercle
- **Dessous / Bijou secret** : uniquement si pertinent narrativement (registre érotique)
- **Vie privée** : si développée dans le récit
- **Interludes** : si le personnage participe à des scènes interludes

### Interludes
Les interludes sont des scènes narratives entre personnages, référencées de manière bidirectionnelle.

**Structure YAML :**
```yaml
interludes:
  - partenaire: "[[01_Bible/Personnages/Personnage — X|X]]"
    lieu: "[Lieu de l'interlude]"
    document: "[[02_Récits/Interludes/Interlude - Lieu - Perso1 - Perso2|Titre]]"
    statut: [canon / à rédiger / draft / à réviser]
```

**Règles :**
- **Bidirectionnel** : si A a un interlude avec B, B doit avoir le même interlude référencé
- **Multi-interludes** : un personnage peut avoir plusieurs interludes avec le même partenaire
- **Convention de nommage** : `Interlude - [Lieu] - [Perso1] - [Perso2]`
- **Localisation vault** : `02_Récits/Interludes/`
- **Statuts possibles** : canon, à rédiger, draft, à réviser

### Conventions
- **Façade / Réalité** : toujours distinguer l'apparence sociale du fonctionnement réel
- **Faille potentielle** : chaque personnage doit avoir une vulnérabilité exploitable
- **Points à définir** : utiliser `?` pour les zones ouvertes
- **Canons** : utiliser `✔` pour les éléments verrouillés

### Statuts possibles
- `brouillon` : en cours de construction
- `canon` : validé, intégrable au récit
- `canon validé` : verrouillé, ne plus modifier sans discussion

---

**Status** : Canon V01 validé
