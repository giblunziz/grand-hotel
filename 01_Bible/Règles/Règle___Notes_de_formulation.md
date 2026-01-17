---
type: regle
id: REGLE-NOTES-FORMULATION
titre: Règle — Notes de formulation
statut: validé
version: v02
---

# Règle — Notes de formulation

## Définition

Les **notes de formulation** sont des instructions contextuelles insérées dans le texte brut, destinées exclusivement à guider Claude lors de la rédaction ou de la reformulation.

## Syntaxe

Toute note de formulation est encadrée par des **accolades** : `{...}`

---

## Types de notes

### 1. Intentions narratives

Indications sur ce qui doit se passer dans le passage.

Exemples :
- `{ici, Sonia observe Selma s'éloigner}`
- `{première fois que Sonia voit Selma de dos}`
- `{micro-tension, Sonia a compris quelque chose}`

### 2. Indications comportementales (DISC)

Référence au système DISC pour préciser l'attitude d'un personnage.

| Code | Attitude | Caractéristiques |
|------|----------|------------------|
| `{DISC rouge}` | Dominance | Assertivité, confrontation directe, prise de contrôle |
| `{DISC jaune}` | Influence | Expressivité, enthousiasme, charme, persuasion |
| `{DISC vert}` | Stabilité | Écoute, empathie, patience, soutien |
| `{DISC bleu}` | Conformité | Analyse, précision, observation, retenue |

### 3. Notes techniques

Indications sur le style, le rythme ou la structure.

Exemples :
- `{phrase courte ici}`
- `{ralentir le rythme}`
- `{insérer description tenue}`

### 4. Tags à valeur (échelle 1-5)

Jauges d'intensité pour moduler le ton d'un passage. Syntaxe : `{tag: valeur}`

#### Érotisme

| Valeur | Intensité | Description |
|--------|-----------|-------------|
| 1 | Neutre | Aucune charge sensuelle |
| 2 | Subtil | Suggestion à peine perceptible, effleurement |
| 3 | Présent | Sensualité assumée mais contenue, le regard s'attarde |
| 4 | *À définir* | — |
| 5 | *À définir* | — |

#### Autres tags disponibles (échelle 1-5)

| Tag | Description |
|-----|-------------|
| `{tension: X}` | Niveau de tension dramatique |
| `{mélancolie: X}` | Charge émotionnelle nostalgique |
| `{danger: X}` | Sentiment de menace ou de risque |
| `{intimité: X}` | Degré de proximité émotionnelle |
| `{confrontation: X}` | Intensité d'un affrontement |

*Les échelles détaillées de ces tags seront définies selon les besoins.*

---

## Règle absolue

Les notes de formulation **ne doivent jamais apparaître** dans le document final produit.

Elles sont :
1. Lues et interprétées par Claude
2. Utilisées pour guider la rédaction
3. **Supprimées** du texte final

---

## Exemple d'application

**Texte source avec notes :**
```
Selma s'est éloignée. {Sonia observe Selma s'éloigner, première vue de dos} {DISC bleu} {érotisme: 3}

Je suis restée un instant immobile.
```

**Texte final produit :**
```
Selma s'est éloignée.

Je l'ai regardée traverser la salle. Sa silhouette droite, sa démarche assurée. La robe ivoire épousait ses hanches à chaque pas, le tissu ondulant légèrement au rythme de sa marche. J'ai laissé mon regard s'attarder une seconde de trop.

Je suis restée un instant immobile.
```

---

## Notes

- Plusieurs notes peuvent être combinées dans un même passage
- L'ordre des notes n'a pas d'importance
- En cas de conflit entre notes, privilégier la cohérence avec le personnage et la scène
