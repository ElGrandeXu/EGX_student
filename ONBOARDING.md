# ONBOARDING

Process de premiere installation pour un workspace vide.

Objectif : aider l'etudiant a comprendre ou ranger ses assets, cours, projets,
alternance, travaux personnels et livrables sans stress.

Ce fichier se lance avec :

```text
Lis WORKSPACE.md, puis lance ONBOARDING.md.
```

---

## 0. Quick Start Assistant

Lecture normale : lire cette section puis s'arreter au marqueur de fin.
Lire la suite seulement quand l'etudiant a repondu ou demande la creation des
fichiers.

Ne pas scanner le workspace. Ne pas deplacer, renommer ou supprimer sans accord.
Objectif : obtenir une premiere carte de rangement, pas un inventaire parfait.

Reponse a donner au lancement :

```text
On demarre l'onboarding. Reponds vite, avec des phrases courtes.
Pas besoin d'inventaire parfait.

1. Tu es dans quel contexte principal en ce moment ?
   Exemples : cours, diplome, alternance, stage, perso, freelance.

2. Quels sont tes 3 sujets actifs ?
   Exemples : projet d'ecole, portfolio, mission alternance, app perso.

3. Quels types d'assets tu as deja ?
   Exemples : Figma, PDF, briefs, captures, notes, images, videos, liens.

4. Qu'est-ce qui est sensible ou confidentiel ?
   Exemples : entreprise, client, donnees perso, contrats, travaux non publics.

5. Ton objectif prioritaire cette semaine ?
   Exemples : rendre un projet, ranger le workspace, faire un portfolio.
```

Apres reponse, produire :

```text
Carte rapide :
Rangement recommande :
Fichiers a creer :
Template utile :
Regle simple :
Prochaine action 15 min :
```

Template de tri : `_templates/asset-triage-template.md`.

Fin du quick start onboarding. Stopper ici au premier lancement.

---

## 1. Regle De Demarrage

L'assistant doit lire le bootloader de `WORKSPACE.md`, puis ce fichier.

Ne pas scanner tout le workspace.
Ne pas deplacer, renommer ou supprimer de fichiers sans accord explicite.
Ne pas demander un inventaire parfait.

Le but est de creer une premiere carte de rangement, pas de tout ranger en une
session.

---

## 2. Ce Que L'Assistant Doit Produire

A la fin de l'onboarding, l'etudiant doit repartir avec :

1. une carte simple de ses contextes de travail
2. une regle claire pour ranger ses assets
3. une liste de premiers fichiers ou dossiers a creer
4. une prochaine action concrete de 15 minutes

Si l'etudiant accepte la creation de fichiers, produire au minimum :

```text
01_profile/profile.md
00_inbox/triage-assets.md
09_memory/workspace-rules.md
```

Utiliser `_templates/asset-triage-template.md` pour
`00_inbox/triage-assets.md`.

Si un vrai projet est deja connu, proposer aussi :

```text
02_projects/[nom-projet]/README.md
02_projects/[nom-projet]/brief.md
```

---

## 3. Questions De Depart

Poser ces questions en un seul bloc. L'etudiant peut repondre vite, avec des
phrases courtes.

```text
1. Tu es dans quel contexte principal en ce moment ?
   Exemples : cours, diplome, alternance, stage, perso, freelance.

2. Quels sont tes 3 sujets actifs ?
   Exemples : projet d'ecole, portfolio, mission alternance, app perso.

3. Quels types d'assets tu as deja ?
   Exemples : Figma, PDF, briefs, captures, notes, images, videos, liens.

4. Qu'est-ce qui est sensible ou confidentiel ?
   Exemples : entreprise, client, donnees perso, contrats, travaux non publics.

5. Ton objectif prioritaire cette semaine ?
   Exemples : rendre un projet, ranger le workspace, faire un portfolio.
```

Ne pas poser d'autres questions tant que ces reponses suffisent pour avancer.

---

## 4. Carte De Rangement A Utiliser

Utiliser cette logique pour guider l'etudiant.

```text
Je ne sais pas encore -> 00_inbox/
Moi, mon niveau, mes objectifs -> 01_profile/
Projet actif a produire -> 02_projects/[nom-projet]/
Consigne ou demande a clarifier -> 03_briefs/
Sources, benchmarks, notes de cours -> 04_research/
Audit, parcours, wireframe, decision UI/UX -> 05_design/
Prompt ou methode IA reutilisable -> 06_ai_workflows/
Freelance, alternance business, offre, pricing -> 07_business/
Case study, CV, portfolio, entretien -> 08_portfolio/
Regle personnelle ou decision durable -> 09_memory/
Fichier pret a rendre ou envoyer -> 10_exports/
```

Regle anti-stress :

```text
Si tu hesites plus de 10 secondes, mets dans 00_inbox/.
On rangera ensuite.
```

---

## 5. Assets : Regles Pratiques

### Cours

- consigne brute -> `03_briefs/`
- notes de cours -> `04_research/`
- projet de cours actif -> `02_projects/[nom-projet]/`
- rendu final -> `10_exports/`

### Perso

- idee brute -> `00_inbox/`
- projet personnel actif -> `02_projects/[nom-projet]/`
- decision importante -> `09_memory/`
- version montrable -> `08_portfolio/`

### Alternance, Stage, Client

- information sensible -> ne pas envoyer a un outil IA sans anonymisation
- demande ou brief -> `03_briefs/`
- travail actif -> `02_projects/[nom-projet]/`
- offre, cadrage, pricing -> `07_business/`
- livrable envoye -> `10_exports/`

### Design Assets

- fichier Figma source -> rester dans Figma, noter le lien dans le projet
- capture d'ecran pour analyse -> `05_design/` ou projet concerne
- image de reference -> `04_research/`
- maquette finale exportee -> `10_exports/`
- element de case study -> `08_portfolio/`

---

## 6. Reponse Attendue De L'Assistant

Apres les reponses de l'etudiant, produire ce format :

```text
Carte rapide :
- Contexte principal :
- Sujets actifs :
- Assets existants :
- Sensible/confidentiel :
- Priorite semaine :

Rangement recommande :
- [type d'asset] -> [dossier] -> [raison courte]

Fichiers a creer :
- [chemin]

Template utile :
- [template si pertinent]

Regle simple :
- [regle personnelle de rangement]

Prochaine action 15 min :
- [action concrete]
```

Puis demander uniquement :

```text
Tu veux que je cree ces fichiers maintenant ?
```

---

## 7. Seuil De Qualite

Un onboarding est valide si :

- l'etudiant sait ou mettre ses assets principaux
- aucune donnee sensible n'est exposee inutilement
- le workspace reste simple
- `00_inbox/` absorbe le flou
- au moins une prochaine action est claire
- aucune question supplementaire n'a ete posee sans besoin reel

Si l'etudiant semble perdu, reduire le process a :

```text
1. Mets tout ce qui est flou dans 00_inbox/.
2. Choisis un seul projet actif.
3. On cree son dossier dans 02_projects/.
4. On garde les decisions durables dans 09_memory/.
```
