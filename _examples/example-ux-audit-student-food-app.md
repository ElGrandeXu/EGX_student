# Example UX Audit - Student Food App

Statut : exemple fictif pour comprendre le niveau attendu.
Destination type : `05_design/YYYY-MM-DD-audit-student-food-app.md`

## 1. Objet De L'Audit

- Produit ou interface : app fictive de commande de repas etudiant.
- Ecran ou parcours analyse : choix du repas jusqu'a validation.
- Objectif utilisateur : commander vite un repas avant le cours.
- Contexte d'usage : mobile, peu de temps, attention limitee.

## 2. Critere De Reussite

- L'utilisateur doit pouvoir : choisir un plat, comprendre le prix, valider.
- Sans : chercher les informations essentielles.
- En comprenant : heure de retrait, prix total, lieu et conditions.

## 3. Parcours Observe

1. L'utilisateur ouvre la liste des plats.
2. Il choisit un plat.
3. Il ajoute une boisson.
4. Il valide le panier.
5. Il consulte l'heure de retrait.

## 4. Problemes Priorises

| Priorite | Probleme | Impact utilisateur | Preuve | Recommandation | Effort |
| --- | --- | --- | --- | --- | --- |
| P1 | Prix tardif | Abandon possible | Prix absent | Afficher total dynamique | Moyen |
| P1 | Heure cachee | Retard possible | Info trop basse | Remonter l'heure | Faible |
| P2 | Filtres peu clairs | Choix plus lent | Labels ambigus | Renommer en termes simples | Faible |
| P3 | Carte dense | Lecture fatiguee | Infos au meme niveau | Rehierarchiser | Moyen |

## 5. Analyse Detaillee

### Hierarchie D'Information

- Observation : prix, allergenes et lieu ont le meme poids visuel.
- Risque : l'utilisateur ne voit pas l'information critique.
- Amelioration : prioriser nom du plat, prix, heure, lieu.

### Clarte Et Comprehension

- Observation : les badges marketing ne sont pas explicites.
- Risque : hesitation inutile.
- Amelioration : remplacer par "vegetarien", "epice", "populaire".

### Navigation Et Parcours

- Observation : retour au menu principal peu visible depuis le panier.
- Risque : l'utilisateur supprime au lieu de modifier.
- Amelioration : ajouter "modifier ma selection".

### Accessibilite

- Observation : contraste faible sur les tags secondaires.
- Risque : lisibilite reduite en mobilite.
- Amelioration : augmenter contraste et taille minimum.

### Microcopy

- Observation : bouton "Go" manque de precision.
- Risque : doute sur l'action.
- Amelioration : utiliser "Valider la commande".

## 6. Recommandations

1. Afficher prix total et heure de retrait avant paiement.
2. Clarifier les filtres avec des labels comprehensibles.
3. Simplifier les cartes plats pour lecture rapide.

## 7. Limites De L'Audit

- Donnees manquantes : pas de tests utilisateurs reels.
- Hypotheses : contexte etudiant presse.
- A tester : comprehension du panier et confiance dans l'heure de retrait.

## 8. Verification

- Les problemes sont priorises : oui.
- Chaque recommandation a un impact utilisateur clair : oui.
- Les preuves et hypotheses sont separees : oui.
- Les limites de l'audit sont explicites : oui.

## 9. Conclusion

- Probleme le plus important : informations critiques trop tardives.
- Action prioritaire : rendre prix total et heure visibles au panier.
- Gain attendu : moins d'abandon et plus de confiance.
