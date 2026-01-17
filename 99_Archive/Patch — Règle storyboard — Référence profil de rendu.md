---
type: regle_patch
id: PATCH-REGLE-STORYBOARD-RENDU
titre: "Patch — Règle storyboard — Référence profil de rendu"
statut: validé
version: v01
---

# Patch — Règle storyboard — Référence profil de rendu

## Objectif
Retirer les exigences “qualité/style” du storyboard et les centraliser dans :
- [[Règle — Profils de rendu visuel]]

## Ajout / remplacement recommandé dans la règle Storyboard
Ajouter une section “Profil de rendu” :

### Profil de rendu
- **Profil par défaut :** A (Nominal — Photo cinéma HQ)
- Les contraintes qualité/style suivent : [[Règle — Profils de rendu visuel]]
- **Override ponctuel autorisé :** `[rendu=A]` ou `[rendu=B]` (ne s’applique qu’à la demande courante)

## Nettoyage recommandé
Supprimer du storyboard (si présent) les répétitions concernant :
- photoréalisme / cinéma,
- 4K / haute résolution,
- éclairage diffus / ombres douces,
- anti-artefacts IA,

Puis conserver uniquement les contraintes **spécifiques storyboard** :
- 1 planche par scène
- aucune typographie sur l’image
- marges blanches 5px entre vignettes
- nommage `sb_CHxx_board*.png`
