# Exemple Tool - Renommage D'Exports

Exemple fictif. A ne pas presenter comme un vrai projet client.

Destination type : `06_ai_workflows/2026-05-21-tool-renommage-exports.md`

## Type Recommande

Tool.

## Raison

La tache est repetitive et deterministe : renommer des exports selon une
convention stable.

## Version 0

- Objectif : renommer des exports selon `YYYY-MM-DD-projet-type-version.ext`.
- Entree : liste de fichiers exportes.
- Sortie : noms propres, coherents et lisibles.
- Limites : ne jamais supprimer les fichiers originaux sans accord.
- Test : 5 fichiers mal nommes donnent 5 noms propres sans perte d'extension.

## Validation

- les noms restent comprehensibles
- aucune donnee n'est supprimee
- le resultat peut etre controle par l'etudiant

A ranger dans : `06_ai_workflows/2026-05-21-tool-renommage-exports.md`
Template utile : `_templates/tool-spec-template.md`
Prochaine action : tester sur 5 copies de fichiers, pas sur les originaux.
