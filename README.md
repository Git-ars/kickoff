# nouveau-projet

Un skill pour Claude Code qui guide le démarrage d'un projet, et les règles permanentes à placer dans son `CLAUDE.md`.

## Utilisation

Ouvre Claude Code dans le dossier de ton nouveau projet, puis écris :

> Télécharge le repo https://github.com/Git-ars/nouveau-projet, suis les instructions d'installation de son README, puis démarre mon nouveau projet.

Une fois le skill installé sur ton ordinateur, `/nouveau-projet` suffit pour les projets suivants.

## Instructions d'installation pour l'agent

1. Clone ce repo dans un dossier temporaire, **en dehors du projet de l'utilisateur**.
2. Copie le dossier `skills/nouveau-projet` dans `~/.claude/skills/nouveau-projet` (sous Windows : `%USERPROFILE%\.claude\skills\nouveau-projet`). S'il existe déjà et que son contenu diffère, montre les différences et demande l'accord de l'utilisateur avant de le remplacer.
3. Lis le fichier `SKILL.md` installé et suis-le directement : le skill peut ne pas apparaître dans la liste avant la prochaine session. Il explique comment créer ou compléter le `CLAUDE.md` du projet.
4. Commence par l'étape 1. N'écris aucun code avant l'étape 6.

## Contenu

| Fichier | Rôle |
| --- | --- |
| [`skills/nouveau-projet/SKILL.md`](skills/nouveau-projet/SKILL.md) | Les 6 étapes de démarrage |
| [`skills/nouveau-projet/modele-CLAUDE.md`](skills/nouveau-projet/modele-CLAUDE.md) | Les règles permanentes, copiées dans le `CLAUDE.md` de chaque projet |

Les étapes : cadrer le projet, étudier l'existant, chercher les failles, réunir les compétences, établir le plan, réaliser.

Pour changer ta méthode, modifie ces fichiers ici, puis demande à ton agent de réinstaller le skill. Les projets déjà lancés gardent leur propre `CLAUDE.md`.
