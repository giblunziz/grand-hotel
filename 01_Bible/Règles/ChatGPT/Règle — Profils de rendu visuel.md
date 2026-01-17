---
type: regle
id: REGLE-PROFILS-RENDU-VISUEL
titre: "Règle — Profils de rendu visuel"
statut: validé
version: v01
---

# Règle — Profils de rendu visuel

## Définition
Cette règle définit les **profils de rendu** (qualité + style) utilisés pour toutes les illustrations du projet.

Objectif :
- centraliser les exigences “qualité/style” (une seule source de vérité),
- permettre plusieurs styles **sans duplication** dans les règles Storyboard / Visuel de scène,
- autoriser un **override ponctuel** par prompt, sans modifier le profil par défaut.

## Portée
- Applicable à : **storyboards de chapitre**, **visuels de scène**, **keyframes**, et toute image narrative.
- Les règles “Storyboard” et “Visuel de scène” doivent **pointer** vers un profil défini ici.

---

## Invariants (communs à tous les profils)

### Contenu et lisibilité
- **Aucun texte visible** sur l’image (pas de titre, pas de noms, pas de bulles, pas de sous-titres).
- Priorité à la **cohérence** : personnages (visages), tenues, accessoires, lieux, époque, ambiance.

### Cadre et rendu
- Composition “cinéma” : plans lisibles, profondeur de champ crédible, cadrages intentionnels.
- **Éviter les artefacts IA** : mains, doigts, symétries involontaires, textures répétées, peau cireuse, halos de sur-accentuation.
- Éclairage : privilégier un rendu naturel/cohérent avec la scène (pas de flash dur gratuit).

### Format de livraison
- Format : **.png**
- Résolution : **haute** (viser 4K quand possible, sinon le plus élevé disponible et net).
- Si une règle impose des contraintes spécifiques (ex. marges 5px entre vignettes), elles s’appliquent en plus.

---

## Profils

### Profil A — Nominal (Photo cinéma HQ)
**Usage :** rendu nominal par défaut (la majorité des visuels du projet).

**Caractéristiques :**
- Photorealisme “studio”.
- Éclairage **diffus** (ombres douces, pas de flash dur).
- Netteté maîtrisée (pas de sur-accentuation).
- Colorimétrie réaliste, contraste modéré.

**Tolérance d’imperfections :**
- Très faible : ce profil vise l’illusion photographique la plus propre possible.

---

### Profil B — Rétro (Photo du passé)
**Usage :** produire des images “archives” (passé, souvenirs, documents, photographies anciennes).

**Caractéristiques :**
- Noir & blanc (ou sépia léger si demandé explicitement).
- Grain film, micro-défauts contrôlés : poussières, fines rayures, vignettage léger.
- Aspect “tirage papier” : coin légèrement corné, micro-pli, bord discret (optionnel).

**Règle d’or :**
- Les “défauts” sont **esthétiques et intentionnels** : ils ne doivent pas rendre l’image illisible ni masquer les éléments narratifs clés.

**Tolérance d’imperfections :**
- Moyenne : certaines “irrégularités” sont voulues, mais les artefacts IA (mains, symétries, peau) restent interdits.

---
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

## Profil par défaut et override

### Profil par défaut
- Le profil par défaut est défini dans chaque règle de production (Storyboard / Visuel de scène).
- Par convention projet : **profil par défaut = A (Nominal)**, sauf indication contraire.

### Override ponctuel (par prompt)
Un override peut être demandé **pour un visuel donné**, sans modifier le défaut.

**Syntaxe recommandée :**
- `[rendu=A]` ou `[rendu=B]` au début de la demande,
- `[rendu=C]` = appliquer **Profil C — Draft (Fusain / crayon)** pour ce visuel uniquement.
- ou “Appliquer Profil B — Rétro pour ce visuel uniquement”.

**Non-propagation :**
- Un override ne modifie **jamais** le profil par défaut et ne s’applique **qu’à la demande courante**.

---

## Tests de conformité (checklist)
- [ ] Aucun texte visible (titres, bulles, labels).
- [ ] Cohérence des personnages (traits, cheveux, âge), tenues et accessoires.
- [ ] Aucune anomalie IA (mains, symétries, textures répétées).
- [ ] Profil appliqué (A ou B) conforme aux caractéristiques ci-dessus).
- [ ] Si profil C : silhouette/pose/cadrage lisibles, détails simplifiés cohérents, finition “fusain” assumée.
