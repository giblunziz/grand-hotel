---
type: contexte_global
id: CTX-GH-GLOBAL
titre: "Contexte verrouillé — Grand Hôtel — Canon global (VN)"
statut: verrouillé
portee: global
priorite: canon
version: v02
derniere_mise_a_jour: 2026-01-08
tags: [canon, global, novela, obsidian, renpy]
---

# Contexte verrouillé — Grand Hôtel — Canon global (VN)

## 0) Finalité de ce document
Ce document fixe le **canon global** de la VN *Grand Hôtel* (narratif + technique).  
Il doit permettre de relancer une conversation à tout moment sans perte de cohérence.

---

## 1) Pitch canonique
Sonia revient après **11 ans d’exil** provoqué par la **mort tragique de ses parents**.  
Unique héritière d’un empire (nom **De Clairval**), elle apprend par la presse qu’une partie des établissements va être **cédée / rachetée**, et que le **Grand Hôtel De Clairval**, premier établissement fondateur, est menacé.

Ce retour n’est pas une nostalgie : c’est une **prise de possession**.  
Sonia revient pour empêcher la disparition / captation de l’hôtel historique et reprendre son héritage au sens large (économique, symbolique, et lié au **Cercle**).

---

## 2) Thèmes et tonalité (verrouillés)
- **Retour / réappropriation** : la protagoniste reprend une place qui lui appartient, sans demander la permission.
- **Pouvoir feutré** : domination sociale, codes, regards, maîtrise, non-dits.
- **Mystère aristocratique** : un monde parallèle sous le monde officiel.
- **Sensualité suggérée, jamais explicite** : érotisme de détails (matières, gestes, chaleur/fraîcheur, posture), sans sexualité frontale.
- **Élégance du style** : diction soignée, images nettes, rythme maîtrisé, introspection en “je”.

---

## 3) Règles d’écriture (verrouillées)
- Quand un personnage pense, il pense en **“je”** (pas “Sonia se demande…”).
- Préférence pour la **description sensorielle** (lumière, textures, tissus, parfums, sons) au service de l’intrigue.
- Le texte doit rester compatible avec les règles de contenu : **pas de description sexuelle explicite**.
- Dialogue : utilisé seulement quand pertinent ; sinon narration + voix intérieure.

---

## 4) Canon narratif de base (faits globaux)
- Sonia est **l’unique héritière**.
- Exil : **11 ans**.
- L’hôtel fondateur menacé : **Grand Hôtel De Clairval**.
- Un groupe / concurrent prédateur tente une **captation** (rachat, restructuration, cession).
- Existence du **Cercle** : organisation influente, codifiée, gouvernée par symboles et non-dits.
- Symbole clé du Cercle (sur la façade) : **ruban** avec une **lune noire** au centre.
- Sonia porte une marque d’appartenance : **tatouage/sceau au creux des reins**, conçu comme une **clé**, secret.
- Identités :
  - **Nom réel : Sonia De Clairval**
  - **Nom de couverture : Sélène Marceau** (nom d’usage à l’hôtel)

---

## 5) Personnages (canon minimal verrouillé)
> Les fiches détaillées vivent dans `01_Bible/Personnages/`. Ici : uniquement l’essentiel global.

### CHAR-SONIA — Sonia De Clairval (couverture : “Sélène Marceau”)
- Protagoniste. Jeune, élégante, contrôle absolu en façade.
- Exil de 11 ans ; revient quand le Grand Hôtel est menacé.
- Manipule les codes sociaux avec froideur calculée quand nécessaire.
- Sensualité suggérée : posture, gestes, matières, regard ; jamais explicite.
- Marque : tatouage/sceau **au creux des reins**.
- Objectif central : reprendre la main sur l’hôtel et son héritage.

### CHAR-VARENNE — Varenne
- Figure d’opposition / tension. Posture d’autorité “chez lui”.
- Méfiant à l’égard de Sonia ; cherche à savoir qui elle est et pourquoi elle est là.
- Tension structurante : contrôle, territoire, hiérarchie, affrontements feutrés.

### CHAR-SELMA — Selma
- **Spin doctor** de Varenne, stratège, calculatrice, toujours plusieurs coups d’avance.
- N’appartient pas au cercle intime au départ.
- Arc canon : finira par choisir Sonia (raison + cœur), mais ce choix se construit.
- Ambiguïté : loyauté, attraction suggérée, intérêt personnel.

### CHAR-NORBERT — Norbert
- Maître d’hôtel, environ **65 ans**.
- Posture sobre, respectueuse, autorité de service ; observateur.
- Interactions clés : regards, sous-texte, “silence institutionnel”.

> Autres personnages : existent et seront ajoutés/figés au fil des chapitres (alliés du Cercle, concurrence, haute bourgeoisie, etc.).

---

## 6) Lieux et ambiance (canon minimal)
- Cadre principal : un **hôtel de luxe** class-chic, mystérieux, pierre, symétrie retenue, orangerie/terrasse/jardins.
- Ambiance sonore validée : **jazz-lounge**.
- Le Grand Hôtel porte des zones clés : hall, réception, grand escalier, restaurant/orangerie, jardins, terrasse, bureaux, zones privées, espace secret lié au Cercle.

---

## 7) Objets / symboles / indices (canon minimal)
- Symbole Cercle : **ruban + lune noire** (discret, déclencheur mémoriel).
- “Sceau” : décliné aussi en accessoires (ex. boutons), à conserver cohérent.
- Documents d’enquête : dossiers, presse, éléments papier (support narratif fréquent).

---

## 8) Format VN : unité de travail = scène (verrouillé)
- Organisation narrative et production : **scène par scène**.
- Chapitre = index et regroupement ; la scène est la **source de vérité** opérationnelle.

---

## 9) Organisation Obsidian (canon technique verrouillé)

### 9.1 Arborescence racine (option B)
- `00_Tableau de bord/`
- `01_Bible/`
- `02_Récit/`
- `03_Assets/`
- `04_RenPy/`
- `05_Blender/`
- `20_Production/` (bloc volontairement séparé)
- `90_Inbox/`
- `99_Archive/`

### 9.2 Séparation des responsabilités
- `01_Bible` = référentiels / canon
- `02_Récit` = scènes/chapitres/choix
- `03_Assets` = images, références, storyboards, keyframes
- `04_RenPy` = labels, variables, exports
- `05_Blender` = sources lourdes
- `20_Production` = QA / tests / issues

### 9.3 Liens Obsidian (règle)
Utiliser **chemin + alias** pour les notes importantes :
`[[02_Récit/Scènes/SCXX-YY — Lieu — Titre|SCXX-YY — Lieu — Titre]]`

Activer : **Automatically update internal links** et privilégier déplacements/renommages via Obsidian.

### 9.4 Nommage des notes
- Chapitre : `CH01 — Titre`
- Scène : `SC01-01 — Lieu — Intitulé`
- Personnage : `CHAR — Nom`
- Lieu : `LOC — Nom`
- Objet : `OBJ — Nom`

---

## 10) Production visuelle (canon technique)
- Qualité visuelle attendue : **photoréaliste cinéma**, très détaillée.
- Sensualité : **suggestion** (postures, tissus, lumière), jamais explicite.
- Storyboard : **1 storyboard par chapitre**, attaché au chapitre.
  - Chemin : `03_Assets/Storyboards/CHxx/`
  - Nom : `sb_CHxx_board_v01.png`
- Keyframes (si utilisées) : `03_Assets/Keyframes/CHxx/`
  - Nom : `kf_CHxx_SCxx-yy_001_v01.png`
- Références : `03_Assets/References/`

---

## 11) Ren’Py / UI (canon technique minimal)
- Ren’Py est l’outil d’implémentation ; la VN est conçue comme un **livre illustré** à embranchements.
- UI validée : fond “velours noir”, zone de dialogue en bas **transparente**, sans cadre, avec un **filet or** en haut.
- Menus de choix : placement traditionnel + une option en surbrillance (style validé).
- Labels Ren’Py : snake_case sans accents/espaces (ex. `ch01_sc01_lac_immobile`).

---

## 12) Gestion des “contextes verrouillés de chapitre”
Après chaque chapitre, produire une note `Contexte verrouillé de chapitre` incluant :
- identité + résumé canonique court
- liste des scènes (id, pivot, sortie)
- faits canoniques
- variables/flags (set/require)
- continuité (dépendances/sorties)
- deltas personnages/lieux
- objets/indices/symboles
- storyboard du chapitre
- **tenues & continuité visuelle** (tenue principale, accessoires, détails signature, variantes)
