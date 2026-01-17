---
type: regle_patch
id: PATCH-REGLE-VISUEL-SCENE-RENDU
titre: "Patch — Règle visuel scène — Référence profil de rendu"
statut: validé
version: v01
---

# Patch — Règle visuel scène — Référence profil de rendu

## Objectif
Retirer les exigences “qualité/style” des visuels de scène et les centraliser dans :
- [[Règle — Profils de rendu visuel]]

## Ajout / remplacement recommandé dans la règle Visuel de scène
Ajouter une section “Profil de rendu” :

### Profil de rendu
- **Profil par défaut :** A (Nominal — Photo cinéma HQ)
- Les contraintes qualité/style suivent : [[Règle — Profils de rendu visuel]]
- **Override ponctuel autorisé :** `[rendu=A]` ou `[rendu=B]` (ne s’applique qu’à la demande courante)

## Nettoyage recommandé
Supprimer de la règle visuel scène (si présent) les répétitions concernant :
- photoréalisme / cinéma,
- 4K / haute résolution,
- éclairage diffus / ombres douces,
- anti-artefacts IA,

Puis conserver uniquement les contraintes **spécifiques visuel scène** :
- visuel “hero” (ou set défini) par scène
- aucun texte sur image
- cohérence stricte personnages/tenues/lieux
