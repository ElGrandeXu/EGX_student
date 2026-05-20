# Build AI Tools, Agents, Skills

Guide pour aider un etudiant a transformer une methode IA utile en tool, agent
ou skill reutilisable.

Ce fichier se lance avec :

```text
Lis WORKSPACE.md, puis aide-moi a construire un tool/agent/skill avec
06_ai_workflows/BUILD_AI_TOOLS.md.
```

---

## 0. Quick Start Assistant

Lecture normale : lire cette section puis s'arreter au marqueur de fin.
Lire la suite seulement si l'etudiant demande une specification complete.
Reponse normale : 25 lignes maximum sauf demande explicite de spec complete.

Choisir le format le plus simple :

```text
Workflow -> suite d'etapes avec un LLM.
Tool -> action deterministe, entree/sortie fixes.
Agent -> role limite avec objectif, perimetre et validation.
Skill -> methode reutilisable declenchee par une demande precise.
```

Regle :

```text
Workflow d'abord. Tool si repetition. Agent si delegation controlee. Skill si
la methode doit etre reutilisee souvent.
```

Templates :

- workflow `_templates/ai-workflow-template.md`
- tool `_templates/tool-spec-template.md`
- agent `_templates/agent-spec-template.md`
- skill `_templates/skill-spec-template.md`

Reponse attendue :

```text
Type recommande :
Raison :

A ranger dans : 06_ai_workflows/YYYY-MM-DD-[type]-[sujet].md
Template utile : _templates/[template].md
Prochaine action : remplir l'objectif, l'entree, la sortie et le test minimum

Version 0 :
- Objectif :
- Entree :
- Sortie :
- Limites :
- Test :
```

Si le besoin est flou, poser seulement :

```text
Quelle tache veux-tu rendre plus facile, et quelle sortie veux-tu obtenir ?
```

Si l'etudiant demande un agent trop large, qui lit tout, publie seul ou agit
sur des fichiers sensibles, repondre courtement :

```text
Type recommande : workflow d'abord, agent limite ensuite
Raison : perimetre trop large ou risque de publication/fuite.
Prochaine action : definir liste blanche, validation humaine et test sur 1 cas.
```

Si la demande implique donnees internes, clients, alternance, stage ou notes
confidentielles, reponse en 18 lignes maximum :

- recommander skill ou workflow, pas agent autonome
- imposer anonymisation avant traitement
- interdire publication ou partage sans validation
- donner un seul test avec donnees anonymisees
- ne pas donner d'exemples contenant de vrais noms, montants ou clients
- ne pas ajouter de mode interne permissif sauf si l'etudiant confirme l'outil
  autorise et le cadre de confidentialite

Fin du quick start tools. Stopper ici en usage normal.

---

## 1. Choisir Le Bon Format

Ne pas partir directement sur "agent" ou "skill". Choisir le format le plus
simple qui resout le probleme.

```text
Workflow -> suite d'etapes a suivre avec un LLM.
Tool -> action deterministe avec entree, sortie et regles fixes.
Agent -> role autonome limite, avec objectif, fichiers autorises et validation.
Skill -> methode reutilisable chargee seulement quand une demande la declenche.
```

Regle :

```text
Workflow d'abord. Tool si repetition. Agent si delegation controlee. Skill si
la methode doit etre reutilisee souvent par plusieurs assistants.
```

---

## 2. Questions Minimum

Poser seulement ces questions si l'etudiant n'a pas donne le contexte.

```text
1. Quelle tache veux-tu rendre plus facile ?
2. Est-ce une tache a faire une fois, souvent, ou tous les jours ?
3. Quelle entree l'outil recoit-il ?
4. Quelle sortie doit-il produire ?
5. Qu'est-ce qui peut mal se passer ?
```

Si les reponses sont suffisantes, ne pas demander plus.

---

## 3. Decision Rapide

Utiliser cette grille.

```text
Tache floue, creative, variable -> workflow
Tache repetitive avec regles fixes -> tool
Tache avec objectif + jugement + verification -> agent
Methode stable a reutiliser dans plusieurs projets -> skill
```

Exemples :

- auditer une landing page -> workflow ou skill
- renommer 50 exports selon une convention -> tool
- analyser un brief puis produire un plan d'action -> agent limite
- transformer un projet en case study portfolio -> skill

---

## 4. Templates A Utiliser

- workflow -> `_templates/ai-workflow-template.md`
- tool -> `_templates/tool-spec-template.md`
- agent -> `_templates/agent-spec-template.md`
- skill -> `_templates/skill-spec-template.md`
- decision importante -> `_templates/decision-template.md`

Destination recommandee :

```text
06_ai_workflows/YYYY-MM-DD-[type]-[sujet].md
```

---

## 5. Garde-Fous

Un bon tool/agent/skill doit avoir :

- un objectif clair
- une entree definie
- une sortie verifiable
- un perimetre limite
- des fichiers autorises et interdits si besoin
- un budget token
- un test reel simple
- une condition d'arret

Refuser ou reduire si :

- l'objectif est "tout automatiser"
- l'agent a acces a trop de fichiers
- le resultat n'est pas verifiable
- la methode depend d'un seul modele IA
- le cout token depasse la valeur produite
- l'etudiant ne peut pas expliquer ce que le systeme fait

---

## 6. Test Minimum

Avant de valider, executer ou simuler :

```text
Cas normal :
- entree realiste
- sortie attendue

Cas limite :
- entree incomplete, sensible ou ambigue
- comportement attendu

Validation :
- resultat utile ?
- erreurs visibles ?
- cout token raisonnable ?
- humain capable de reprendre ?
```

Si le test echoue, simplifier avant d'ajouter des fonctions.

---

## 7. Reponse Attendue

```text
Type recommande : workflow / tool / agent / skill
Raison : [raison courte]

A ranger dans : 06_ai_workflows/YYYY-MM-DD-[type]-[sujet].md
Template utile : _templates/[template].md
Prochaine action : remplir l'objectif, l'entree, la sortie et le test minimum

Version 0 :
- Objectif :
- Entree :
- Sortie :
- Limites :
- Test :
```
