# workflow.md — Workflows recommandés pour Claude Code

## 1. Analyse (Explore → Plan → Confirm → Code → Commit)
À utiliser pour :
- debugging
- modification incertaine
- codebase existante
- refactor sensible

Étapes :
1. Explore : lire, analyser, poser des hypothèses
2. Plan : proposer des options claires
3. Confirm : attendre validation
4. Code : appliquer un diff minimal
5. Commit : valider l’étape

---

## 2. TDD (Write tests → Commit → Code → Iterate → Commit)
À utiliser pour :
- ajout de features
- prévention de régressions
- architecture claire

Étapes :
1. Test qui échoue
2. Commit
3. Implémentation
4. Itération jusqu’à succès
5. Commit final

---

## 3. UI (Write code → Screenshot → Iterate)
À utiliser pour :
- interfaces graphiques
- pixel-perfect
- pages web

Étapes :
1. Écrire le code
2. Prévisualiser
3. Ajuster

---

## Rappels Claude Code
- Utiliser des instructions précises
- Diffs atomiques
- Pas de modifications massives sans accord
- Prioriser la simplicité

