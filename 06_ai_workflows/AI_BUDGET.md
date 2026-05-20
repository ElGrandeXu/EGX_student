# Budget IA

Workflow pour controler le cout, les tokens et la dependance aux abonnements.

Objectif : produire mieux avec moins de contexte, moins d'outils et moins de
sorties inutiles.

---

## Regle Centrale

```text
Un token doit servir une decision, une verification ou un livrable.
```

Si la reponse ne change pas l'action suivante, elle est trop longue.

---

## Avant De Demander A L'IA

Choisir un mode :

- `compact` : action directe, cout minimal
- `standard` : livrable structure
- `deep` : decision risquee ou critique

Donner seulement :

- objectif
- contexte utile
- contrainte
- sortie attendue

Ne pas donner :

- tout l'historique
- tout le workspace
- des fichiers non relies a la demande
- une demande vague qui force l'IA a deviner

---

## Prompt Budget

```text
Lis seulement le bootloader de WORKSPACE.md.
Mode compact.
Mon objectif : [objectif].
Contexte utile : [3 lignes max].
Sortie attendue : [format].
Ne lis aucun autre fichier sans raison.
```

---

## Checklist

- ai-je vraiment besoin d'IA pour cette etape ?
- ai-je donne le minimum de contexte utile ?
- ai-je demande un format de sortie precis ?
- ai-je evite le mode deep par reflexe ?
- puis-je reutiliser un template au lieu de reprompt ?

---

## Quand Payer Plus Peut Etre Justifie

- livrable client ou jury important
- decision strategique
- verification critique
- comparaison d'options qui evite des heures de travail

Sinon, commencer en `compact`.
