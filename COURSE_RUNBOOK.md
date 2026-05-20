# COURSE_RUNBOOK

Document pour l'enseignant.

Ce fichier sert a derouler le cours ECV autour de `EGX_student`.
Il n'est pas la doctrine du workspace. La source de verite reste
`WORKSPACE.md`.

---

## 1. Intention Du Cours

Donner aux etudiants un systeme de travail IA portable, ethique et durable.

Le cours ne vise pas a leur montrer un nouveau prompt magique, ni a leur vendre
un outil. Il vise a leur faire comprendre qu'ils doivent construire une methode
qui survit aux modeles, aux plateformes, aux bans, aux limites d'abonnement et
aux effets de mode.

Message central :

```text
Le modele est interchangeable. Le workspace est l'infrastructure.
```

### Presentation Du Workspace En 10 Minutes

Objectif : montrer que le workspace est un systeme de travail, pas un dossier
de prompts.

Deroule :

1. Ouvrir `README.md` pour donner le point d'entree humain.
2. Lancer `ONBOARDING.md` avec un exemple etudiant simple.
3. Montrer `00_inbox/` comme zone anti-stress.
4. Montrer `02_projects/` comme espace d'execution.
5. Montrer `06_ai_workflows/BUILD_AI_TOOLS.md`.
6. Montrer `10_exports/` comme endroit des livrables propres.

Message a dire :

```text
Le but n'est pas de tout ranger parfaitement. Le but est de ne plus perdre le
fil quand vous changez d'outil IA, de cours, de projet ou de contexte.
```

---

## 2. Positionnement A Dire En Intro

Les bases sont acquises :

- parler avec un LLM
- generer une image
- generer une video
- tester des outils
- demander des idees

Le sujet du jour est le niveau au-dessus :

- organiser son travail
- garder une memoire
- produire des livrables propres
- apprendre sans tricher
- utiliser l'IA sans dependance a un fournisseur
- transformer l'IA en methode professionnelle

Phrase utile :

```text
Aujourd'hui, on ne va pas apprendre a utiliser un outil IA. On va apprendre a
construire un environnement que n'importe quel outil IA peut comprendre.
```

---

## 3. Recadrage Sur "Faire Du Profit Avec Claude"

Si les etudiants parlent surtout de faire du profit avec Claude, recadrer sans
les humilier.

Position :

- vouloir gagner de l'argent n'est pas le probleme
- vendre une illusion de competence est le probleme
- un client ne paie pas "de l'IA"
- un client paie un resultat clair, utile et fiable
- l'IA peut accelerer la production, pas remplacer la responsabilite

Phrase utile :

```text
Vous ne vendrez pas Claude. Vous vendrez un probleme resolu, avec une methode
claire, des limites explicites et une preuve de competence.
```

---

## 4. Objectifs Pedagogiques

A la fin du cours, l'etudiant doit pouvoir :

1. Expliquer pourquoi un workspace ne doit pas dependre d'un seul LLM.
2. Utiliser `WORKSPACE.md` comme source de verite.
3. Savoir ou mettre une idee, un brief, un projet, une recherche, un livrable.
4. Utiliser un template pour produire un travail structure.
5. Comprendre la difference entre exemple, template et projet reel.
6. Faire une fin de session propre.
7. Formuler une offre ou un projet sans promettre une fausse expertise.
8. Comprendre que le contexte IA a un cout et qu'une bonne reponse n'est pas
   forcement une longue reponse.

---

## 5. Materiel Necessaire

Minimum :

- dossier `EGX_student`
- un editeur de texte
- un LLM disponible
- possibilite de lire des fichiers Markdown

Optionnel :

- Figma
- navigateur
- captures d'ecran d'interfaces
- projets portfolio existants

Important :

Le cours doit rester utile meme si un etudiant n'a pas Claude, Codex ou un
abonnement payant.

Le meme workspace doit pouvoir etre compris par ChatGPT, Claude, Codex,
OpenCode ou un modele open source. L'objectif est de ne pas bloquer un etudiant
parce qu'il n'a pas acces a l'outil le plus cher du moment.

---

## 6. Deroule Court - 2 Heures

### 00:00 - 00:10 - Intro

Objectif :

- poser le probleme de dependance aux modeles
- expliquer la logique du workspace
- annoncer que le cours produit un systeme reutilisable

Action :

- montrer la racine `EGX_student`
- pointer `WORKSPACE.md`
- expliquer que les adaptateurs ne sont pas la doctrine

Validation :

- les etudiants savent dire ou se trouve la source de verite

### 00:10 - 00:25 - Demo Du Workspace

Objectif :

- rendre l'architecture non stressante

Action :

- ouvrir `WORKSPACE.md`
- montrer `Demarrage Rapide En 5 Minutes`
- montrer `Regle Anti-Stress De Rangement`
- montrer `00_inbox/`
- montrer `_templates/`
- montrer `_examples/`

Message :

```text
Vous n'avez pas besoin de classer parfaitement. Si vous hesitez, vous capturez
dans `00_inbox/`, puis l'assistant vous aide a ranger.
```

Validation :

- les etudiants comprennent que `00_inbox/` est le filet de securite

### 00:25 - 00:45 - Exercice Guide

Objectif :

- transformer une idee floue en brief propre

Prompt :

```text
Lis WORKSPACE.md. Mon idee est : [idee floue].
Aide-moi a la transformer en brief clair, rangeable dans 03_briefs/.
Explique tes hypotheses et termine par une verification.
```

Action :

- ouvrir `_templates/brief-template.md`
- ouvrir `_examples/example-brief-portfolio-redesign.md`
- faire remplir un brief simple

Validation :

- chaque etudiant obtient un brief avec contexte, probleme, objectif,
  perimetre, questions ouvertes et prochaine action

### 00:45 - 01:15 - Exercice Autonome

Choisir un des trois parcours :

1. UI/UX : auditer une interface avec `ux-audit-template.md`
2. Portfolio : transformer un projet en case study avec
   `case-study-template.md`
3. Business : cadrer une petite offre avec `freelance-offer-template.md`

Regle :

- utiliser un template
- lire un exemple correspondant
- produire un livrable court
- expliciter les limites

Validation :

- le livrable est rangeable dans le bon dossier
- l'etudiant peut expliquer son role et ses limites

### 01:15 - 01:35 - Restitution

Objectif :

- montrer que l'IA n'est pas le travail final

Questions :

- Quel probleme avez-vous clarifie ?
- Quel template avez-vous utilise ?
- Qu'est-ce que l'IA a aide a faire ?
- Qu'est-ce qui reste de votre responsabilite ?
- Qu'est-ce qui est encore incertain ?

Validation :

- les etudiants distinguent sortie IA, jugement humain et preuve de travail

### 01:35 - 01:50 - Fin De Session Propre

Prompt :

```text
Lis WORKSPACE.md. Fais une fin de session propre : resume ce qui a ete produit,
ce qui reste a faire, les decisions a garder, les limites, et le dossier ou
ranger chaque element.
```

Action :

- faire noter une decision durable si necessaire dans `09_memory/`
- faire identifier le prochain livrable

Validation :

- chaque etudiant repart avec une prochaine action claire

### 01:50 - 02:00 - Message Final

Message :

```text
Votre avantage ne sera pas de connaitre le dernier outil. Votre avantage sera
d'avoir une methode claire, verifiable, portable, et de savoir expliquer ce que
vous faites avec ou sans IA.
```

---

## 7. Deroule Long - 3 Heures

Utiliser le deroule 2 heures, puis ajouter :

### Atelier Reprise Projet

Objectif :

- tester le workspace sur un vrai projet etudiant

Action :

- chaque etudiant choisit un projet existant
- il cree ou simule un dossier dans `02_projects/`
- il identifie le brief, la recherche, les decisions et le livrable final

Validation :

- le projet a une structure minimale claire

### Atelier Offre Responsable

Objectif :

- recadrer le desir de profit vers la valeur

Action :

- ouvrir `freelance-offer-template.md`
- remplir une offre limitee
- verifier la promesse, la preuve et les limites

Validation :

- l'offre ne vend pas "de l'IA"
- elle vend un resultat comprehensible
- elle ne promet pas ce qui n'est pas prouvable

---

## 8. Demo Recommandee

### Demo 1 - Le Workspace Survit Au Modele

Dire :

```text
Je peux ouvrir ce dossier avec ChatGPT, Claude, Codex, OpenCode ou un modele
open source. Le modele change, mais la logique reste.
```

Montrer :

- `WORKSPACE.md`
- `AGENTS.md`
- `CLAUDE.md`
- `OPENCODE.md`

Point cle :

Les fichiers adaptateurs sont courts. Ils renvoient vers `WORKSPACE.md`.

### Demo 2 - Anti-Stress

Cas :

```text
J'ai une idee de projet mais je ne sais pas quoi en faire.
```

Montrer :

- `00_inbox/`
- `03_briefs/`
- la route simple dans `WORKSPACE.md`

Point cle :

Le systeme absorbe le flou.

### Demo 3 - Template + Exemple

Cas :

```text
Je dois auditer une interface.
```

Montrer :

- `_templates/ux-audit-template.md`
- `_examples/example-ux-audit-student-food-app.md`
- `05_design/`

Point cle :

Le template structure. L'exemple montre le niveau. Le vrai travail va dans le
bon dossier.

### Demo 4 - Sobriete Token

Cas :

```text
Explique-moi mon projet en detail, lis tout le workspace et fais-moi un plan.
```

Recadrage :

```text
On ne paie pas l'IA pour lire du bruit. On lui donne le minimum de contexte
utile et on demande une sortie exploitable.
```

Montrer :

- `Sobriete Token` dans `WORKSPACE.md`
- `Budget Token` dans `_templates/ai-workflow-template.md`
- le bloc `A ranger dans / Template utile / Prochaine action`

Point cle :

Une reponse courte n'est pas une reponse pauvre si elle garde les decisions,
les limites, les preuves et la prochaine action.

---

## 9. Phrases De Recadrage Utiles

Si un etudiant dit : "Je veux juste utiliser Claude pour gagner de l'argent."

Reponse :

```text
Commence par definir ce que tu sais vraiment livrer. Ensuite on verra comment
l'IA peut accelerer la production.
```

Si un etudiant veut tout automatiser :

```text
Automatiser un mauvais process donne juste un mauvais resultat plus vite.
On clarifie d'abord la methode.
```

Si un etudiant veut cacher l'IA :

```text
Le probleme n'est pas d'utiliser l'IA. Le probleme est de mentir sur ton role,
tes sources ou ton niveau.
```

Si un etudiant est perdu dans les dossiers :

```text
Tu n'as pas besoin de choisir parfaitement. Mets-le dans `00_inbox/`, puis on
rangera quand l'action sera claire.
```

Si un etudiant produit un rendu beau mais vide :

```text
Le rendu est une surface. Montre le probleme, les decisions, les limites et la
preuve que ton choix a du sens.
```

Si un etudiant demande beaucoup trop de contexte :

```text
Plus de contexte n'est pas toujours mieux. Donne d'abord l'objectif, le fichier
utile et le format attendu. On chargera plus seulement si c'est necessaire.
```

---

## 10. Erreurs A Surveiller

- les etudiants copient les exemples comme contenu reel
- ils confondent template et livrable final
- ils veulent tout mettre dans `02_projects/`
- ils utilisent `10_exports/` pour des brouillons
- ils creent de nouveaux dossiers au lieu d'utiliser l'existant
- ils laissent l'IA inventer des sources
- ils gonflent leur role dans un case study
- ils vendent "de l'IA" au lieu d'un resultat
- ils oublient de faire une fin de session

Recadrage general :

```text
On ne cherche pas a avoir plus de fichiers. On cherche a avoir moins de flou.
```

---

## 11. Criteres De Succes Du Cours

Le cours est reussi si au moins une majorite d'etudiants repart avec :

- un brief propre
- ou un audit UX priorise
- ou un case study mieux structure
- ou une offre freelance responsable

Et surtout :

- ils savent utiliser `WORKSPACE.md`
- ils comprennent que le LLM est interchangeable
- ils savent que `00_inbox/` absorbe le flou
- ils savent distinguer template, exemple et projet reel
- ils savent expliciter leurs limites
- ils comprennent que l'IA ne remplace pas leur responsabilite

---

## 12. Check Final Avant Le Cours

- `WORKSPACE.md` est present.
- `AGENTS.md`, `CLAUDE.md`, `OPENCODE.md` renvoient vers `WORKSPACE.md`.
- les dossiers racine sont presents.
- chaque dossier a un `README.md`.
- `_templates/` contient les templates essentiels.
- `_examples/` contient des exemples fictifs.
- le message central est clair.
- les exercices peuvent fonctionner sans abonnement payant.

---

## 13. Sortie Attendue Pour Les Etudiants

Chaque etudiant doit repartir avec au moins un des elements suivants :

- un brief exploitable
- un audit UX priorise
- un case study structure
- une offre freelance responsable
- une methode IA reutilisable
- une prochaine action claire

Le livrable peut etre imparfait. Il doit etre clair, honnete et reprenable.

---

## 14. Note Enseignant

Ne pas faire du workspace une demonstration de puissance.

Le sujet n'est pas :

- "regardez ce que l'IA peut faire"
- "voici comment devenir expert partout"
- "voici comment gagner vite de l'argent"

Le sujet est :

- construire un systeme de travail
- garder son autonomie
- produire mieux
- documenter ses choix
- apprendre sans tricher
- vendre une valeur reelle

Phrase de cloture possible :

```text
Votre systeme de travail est plus important que le modele que vous utilisez
aujourd'hui.
```
