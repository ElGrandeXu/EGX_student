# TROUBLESHOOTING

Problemes courants et corrections simples.

Utilise ce fichier avec :

```text
Lis uniquement le bootloader de WORKSPACE.md jusqu'au marqueur, puis
TROUBLESHOOTING.md. Mon probleme est [...]
```

Ne pas lire un nombre fixe de lignes de `WORKSPACE.md`.

---

## L'IA Lit Trop De Fichiers

Correction :

```text
Lis seulement le bootloader de WORKSPACE.md, puis le fichier utile.
Ne scanne pas le workspace.
```

Verification :

- l'assistant cite les fichiers lus
- il ne lance pas de recherche globale
- il ne charge pas les dossiers sans raison

---

## Je Ne Sais Pas Ou Ranger

Correction :

```text
Mets dans 00_inbox/ si tu hesites plus de 10 secondes.
```

Puis demande un tri :

```text
Lis WORKSPACE.md. Aide-moi a router ces elements : [liste].
```

---

## J'ai Des Donnees Sensibles

Correction :

- ne pas envoyer les noms clients, donnees internes ou contrats a l'IA
- anonymiser avant analyse
- garder les exports publics separes des fichiers internes

Prompt :

```text
Aide-moi a anonymiser cette description avant de l'utiliser avec une IA.
```

---

## L'IA Pose Trop De Questions

Correction :

```text
Agis avec une hypothese raisonnable. Pose une seule question seulement si elle
bloque vraiment.
```

---

## La Reponse Est Trop Longue

Correction :

```text
Mode compact. Donne le dossier, le template, la prochaine action et rien de
plus sauf risque important.
```

---

## Je Veux Tout Automatiser

Correction :

1. Transformer d'abord en workflow.
2. Tester sur un cas reel.
3. Passer en tool, agent ou skill seulement si le gain est prouve.

Fichier utile :

```text
06_ai_workflows/BUILD_AI_TOOLS.md
```

---

## Le Workspace Devient Stressant

Correction :

- ne cree pas de nouveau dossier
- garde `00_inbox/` comme zone tampon
- choisis un seul projet actif
- range seulement ce qui sert cette semaine
