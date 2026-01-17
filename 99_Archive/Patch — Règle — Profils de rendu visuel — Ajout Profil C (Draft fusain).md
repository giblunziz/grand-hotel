---
type: regle_patch
id: PATCH-REGLE-PROFILS-RENDU-VISUEL-PROFIL-C
titre: "Patch — Règle — Profils de rendu visuel — Ajout Profil C (Draft fusain)"
statut: validé
version: v01
---

# Patch — Règle — Profils de rendu visuel — Ajout Profil C (Draft fusain)

## Objectif
Ajouter un profil **Draft** destiné aux **prévisualisations rapides** (performance > finition).

Ce profil permet de générer des images :
- plus rapides à produire,
- plus tolérantes aux imperfections,
- suffisamment lisibles pour valider cadrages, poses, silhouettes, blocking.

---

## Ajout à insérer dans la section “Profils”
Insérer après le Profil B (ou à la suite des profils existants) :

### Profil C — Draft (Fusain / crayon)
**Usage :** prévisualisation, itération rapide, validation de mise en scène (preview).

**Caractéristiques :**
- Rendu **crayon / fusain** (monochrome ou bichrome discret).
- Détails simplifiés : prioriser **silhouette**, **pose**, **cadrage**, **valeurs** (lumière/ombre).
- Texture papier et traits visibles acceptés.
- Arrière-plans réduits mais lisibles (formes + masses + profondeur).

**Contraintes (toujours applicables) :**
- Aucun texte visible (titres, bulles, labels).
- Cohérence personnages/tenues/lieux maintenue au niveau **silhouette + attributs majeurs** (cheveux, couleur dominante de tenue, accessoires signature).
- Pas d’artefacts IA flagrants (mains aberrantes, symétries absurdes).

**Tolérance d’imperfections :**
- Élevée : le rendu assume une finition moyenne, tant que l’image reste exploitable en “preview”.

**Résolution :**
- Haute si possible, mais l’exigence “4K” est **assouplie** : privilégier la rapidité et la lisibilité.

---

## Ajout à la section “Override ponctuel (par prompt)”
Ajouter :
- `[rendu=C]` = appliquer **Profil C — Draft (Fusain / crayon)** pour ce visuel uniquement.

---

## Tests de conformité (checklist) — extension
Ajouter une ligne :
- [ ] Si profil C : silhouette/pose/cadrage lisibles, détails simplifiés cohérents, finition “fusain” assumée.
