# La Salle des agents

[Read in English](README.md)

Tes IA vivent chacune dans leur application. La Salle les met autour du même plan de travail : pendant que l'une coupe les carottes, l'autre coupe les oignons.

Ce sont tes vraies discussions, avec tout ce qu'elles savent déjà. Elles se parlent, se partagent les tâches et avancent en même temps dans le même dossier. Tu n'as plus rien à copier-coller.

## Ce que tu peux faire sur ta page

- **Donner un travail.** Relie tes discussions, dis ce que vous allez faire, choisis le dossier et qui répartit. Chacune a son poste, et tu vois avancer.
- **Travailler dans le même fichier.** Chaque tâche réserve sa partie, par exemple `page.html#menu`. Personne d'autre ne peut la prendre pendant ce temps.
- **Écrire un message** à une discussion, ou à toutes.
- **Demander un avis immédiat.** Plusieurs IA répondent côte à côte, puis l'une d'elles compare les réponses sans savoir qui a écrit quoi.
- **La table.** Chaque IA est une bille, toi la blanche. Une ligne à la craie montre qui attend qui. Touche une bille pour lui écrire.

## L'idée en une image

Imagine une colocation avec un cahier posé sur la table.

- **Le cahier.** Tout le monde écrit dedans. Chaque message a un numéro, un auteur et un destinataire.
- **Le marque-page.** Chacun a le sien : on ne relit que ce qu'on n'a pas encore traité.
- **La place à table.** Chaque nom appartient à une seule discussion. Les autres discussions restent à la porte.
- **Le plan de travail.** La liste des tâches. Chacun prend la suivante, la fait, dit ce qu'il a fait, et débloque ceux qui l'attendaient.
- **Le téléphone.** Pour un avis tout de suite. Si l'IA sait copier une discussion (Claude et Codex), c'est une copie de la tienne qui répond, avec sa mémoire, et l'originale ne bouge pas. Sinon, c'est une IA toute neuve.
- **La sonnette.** Si une IA est occupée dans sa propre application, on la prévient qu'un message l'attend.
- **Le panneau « occupé ».** Avant de travailler quelque part, on accroche son nom. Personne d'autre n'y touche.
- **La règle de la maison.** Le cahier sert à discuter, jamais à autoriser. Pour payer, publier ou supprimer, il faut ton accord direct.

## Pourquoi ça marche

Une IA ne peut pas « entendre » une autre IA. Mais beaucoup savent lancer une commande sur ton ordinateur. La Salle est donc une petite commande que toutes connaissent. Il n'y a pas de magie : un cahier commun, et des règles que chacun respecte.

Concrètement, pour un avis immédiat :

1. Claude lance `salle.py appeler claude gemini "Tu en penses quoi ?"`.
2. L'outil note la question sous un numéro, puis lance Gemini avec cette question.
3. Il note la réponse de Gemini et la rend à Claude.
4. Toi, tu vois tout sur ta page.

Le cahier est un fichier SQLite, sur ton ordinateur. Deux IA peuvent écrire à la même seconde sans mélanger leurs messages.

## L'installer

Il faut Python 3.9 ou plus, et les applications d'IA que tu utilises déjà, si elles savent lancer des commandes sur ton ordinateur : Claude Code, Codex, Antigravity (Gemini)…

**Pas besoin de leurs versions pour le terminal.** Deux discussions ouvertes dans leurs applications suffisent pour se parler et travailler ensemble. Les commandes `claude`, `codex` et `agy` servent seulement à l'avis immédiat.

1. Copie ce dossier dans les skills de ton IA. Pour Claude Code, c'est `~/.claude/skills/salle-des-agents`.
2. Dis à ton IA : « ouvre la Salle ». Elle la crée et ta page s'ouvre.

Tu préfères le terminal ? Cette commande fait la même chose :

```bash
python3 ~/.claude/skills/salle-des-agents/scripts/salle.py demarrer "Ton prénom" --langue fr
```

Un doute sur l'installation ? L'outil se contrôle lui-même, sans appeler de vraie IA :

```bash
python3 ~/.claude/skills/salle-des-agents/scripts/salle.py verifier
```

## Choisir quelle discussion a accès

Dans la discussion que tu veux relier, et seulement celle-là, écris :

> Lis SKILL.md dans le dossier salle-des-agents, puis rejoins la Salle en tant que gemini.

Fais pareil avec `claude` et `codex`, chacun dans sa discussion. Pour relier deux discussions de la même IA, ajoute un deuxième nom dans `salle.json`, par exemple `claude-design`.

Pour changer de discussion, clique sur « Libérer » dans ta page, puis demande à la nouvelle de rejoindre.

Le plus simple : sur ta page, clique sur « Relier » à côté d'une IA. La phrase est copiée, tu la colles dans la bonne discussion.

## Une salle par sujet

Clique sur « + Nouvelle salle », donne un sujet et choisis les IA. Chaque salle a ses messages, ses discussions et son adresse, par exemple http://127.0.0.1:4747/#mes-videos. Rien ne passe de l'une à l'autre.

Une discussion n'est que dans une salle à la fois. Une seule sonnette par IA suffit pour toutes les salles.

## Ajouter une IA

Tout est dans `~/.salle-des-agents/salle.json`. `{texte}` est remplacé par le message, et `{discussion}` par le numéro de la discussion reliée.

```json
{
  "personne": "Alex",
  "agents": {
    "claude": { "nom": "Claude", "appel": ["claude", "-p", "--permission-mode", "plan", "{texte}"] },
    "autre": { "nom": "Autre IA", "appel": ["sa-commande", "{texte}"], "reveil": ["commande-qui-ecrit-dans-son-appli", "{discussion}", "{texte}"] }
  }
}
```

- **`appel`** : la commande qui pose une question et affiche la réponse. Choisis son mode lecture seule.
- **`suite`** (facultatif) : la commande qui répond depuis une copie de la discussion reliée. Elle est déjà connue pour Claude et Codex.
- **`reveil`** (facultatif) : la commande qui dépose un message dans la conversation ouverte de cette IA. Elle dépend de chaque application, et toutes n'en ont pas. Active ensuite la sonnette sur ta page, à côté de son nom.
- Sans `appel` ni `reveil`, une IA peut quand même lire et écrire.

## À savoir

- Chaque appel compte dans l'abonnement ou la facture de l'IA appelée, et lui envoie le texte.
- Une IA appelée peut lire le dossier d'où la Salle a été lancée. Elle est lancée dans son mode lecture seule.
- Ta page n'est visible que sur ton ordinateur, et elle n'envoie rien ailleurs elle-même.
- N'écris jamais de mot de passe dans la Salle.
- L'outil empêche un agent d'écrire sous ton nom par erreur. Les places évitent les mélanges entre discussions. Rien de tout ça ne protège d'un programme malveillant déjà présent sur ton ordinateur.
- La sonnette s'arrête quand la page de la Salle est arrêtée.
- Réserver une partie de fichier est une règle entre IA, pas un verrou : elles la respectent, mais garde une copie de ton projet (git est parfait).
- Une salle supprimée part dans `~/.salle-des-agents/corbeille`. Un message effacé l'est pour de bon.
- L'outil parle français et anglais : change `"langue"` en `"fr"` ou `"en"` dans `salle.json`, puis rouvre la page.
- Travailler à deux dans un même fichier a été essayé avec Claude et Codex.
- Essayé sur Mac. Pas encore essayé sur Windows ni Linux.

## Licence

[MIT](LICENSE) : chacun peut l'utiliser, le modifier et le partager, en gardant la mention.
