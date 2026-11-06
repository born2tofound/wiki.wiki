# Contributing

La méthode est commune aux trois dépôts et s'applique aux humains comme aux
agents. Source :
[`CONTRIBUTING.md`](https://github.com/born2tofound/.github/blob/main/CONTRIBUTING.md).
Chaque dépôt ajoute ses commandes dans son `README.md` et ses règles dans
`AGENTS.md` ; en cas de divergence, la règle la plus stricte gagne. Règle
centrale : `main` est toujours verte, rien n'est poussé directement dessus, une
branche = un sujet.

## Branches

```text
<type>/<ticket>-<short-kebab-case-description>
```

Exemples : `feat/412-export-csv`, `fix/auth-token-expires-too-late`,
`docs/update-readme-installation`. La branche est courte (quelques jours),
repart d'un `main` à jour et se rebase (`git fetch --prune && git rebase
origin/main`) plutôt que de merger `main`. Une branche mergée est supprimée,
y compris côté remote. Noms interdits : `dev`, `test`, `patch`, `v2`, `wip`.

## Commits

Conventional Commits, titre ≤ 72 caractères, impératif présent, sans point
final.

```text
<type>(<scope>): <description>

<body : le pourquoi, pas le comment>
<footer : BREAKING CHANGE, refs, co-authors>
```

Types : `feat` (capacité visible), `fix` (bug), `docs`, `style` (formatage sans
changement de sens), `refactor`, `perf`, `test`, `build` (dépendances,
outillage), `ci`, `chore`.

| Dépôt | Scopes |
| --- | --- |
| `btbf-api` | `api`, `model`, `repo`, `service`, `config`, `deps`, `ci`, `docker`, `docs` |
| `btbf-front` | `app`, `ui`, `i18n`, `api`, `ci`, `deps`, `docs` |
| `btbf-platform` | `compose`, `deps`, `ci`, `docs` |

Un commit = un changement cohérent, réversible seul. Pas de `wip`, pas de
reformatage massif mélangé à du fonctionnel. Un correctif cite son issue
(`Closes #123`).

## Pull Requests

1. Branche rebasée sur `main`, historique nettoyé, PR en **draft**.
2. Un seul sujet ; viser **moins de 400 lignes utiles**.
3. Titre au format Conventional Commits (il devient le message de squash).
4. Description : contexte, changement, procédure de vérification, points
   d'attention, captures si l'UI change.

Une PR sans description ou sans test manuel expliqué est fermée sans revue.
Pas de code mort, pas de `TODO` sans ticket, pas de `console.log`, pas de
secret, pas de chemin local en dur.

## Revue

- Relire son propre diff avant de demander une revue (`git diff origin/main...`).
- Reviewer dans la journée si possible, commenter le code et jamais la
  personne.
- Tags : `[blocking]`, `[security]`, `[bug]` à résoudre ; `[nit]`,
  `[suggestion]`, `[question]` laissés à l'auteur.
- Approbation explicite ou demande de changement — pas de « LGTM » sans
  lecture ; ne pas merger sa propre PR sans approbation. Bloquent le merge : CI
  rouge, conflit, branche en retard, approbation manquante, commentaire
  bloquant ouvert, secret ou binaire lourd ajouté.

## Merge et versions

| Cas | Méthode |
| --- | --- |
| PR ordinaire | **Squash and merge** |
| Branche propre à 1 commit | Rebase and merge (fast-forward) |
| Correctif de production urgent | Merge commit, consigné dans la PR |

La branche source est supprimée. Le message de squash reprend le titre de la PR
et le corps utile, pas la liste des commits intermédiaires.

SemVer `MAJOR.MINOR.PATCH`, tag annoté `vX.Y.Z` sur `main`, jamais sur une
branche. `CHANGELOG.md` est généré depuis les commits ou tenu à la main dans le
même commit que le bump. Une release doit permettre de reconstruire l'artefact.

## CI

| Dépôt | Étapes |
| --- | --- |
| `btbf-api` | Python 3.13 → `ruff check .` → `pytest -q` → `docker build` ; job `sonar` optionnel si `SONAR_TOKEN` existe |
| `btbf-front` | Node 22 + pnpm 9.15 → `pnpm lint` → `pnpm typecheck` (`tsc --noEmit`) → `pnpm build` |
| `btbf-platform` | `docker compose config -q` sur `compose.yaml` et `compose.dev.yaml` → `shellcheck scripts/*.sh` |

Chaque dépôt applicatif exécute aussi `pr-title.yml`, qui vérifie le titre de
PR contre Conventional Commits. Les tests de l'API sont **hermétiques** : aucun
Mongo, aucun réseau, aucun `.env`.

Gates locales : `bash scripts/prepush.sh` (ruff → pytest côté API, lint →
typecheck → build côté front) et `bash scripts/install-git-hooks.sh`.

## Issues et suivi

- Bug → modèle _Bug report_ du dépôt concerné : contexte, reproduction, preuve,
  impact.
- Proposition → modèle _Feature request_ : décrire le besoin avant la solution.
- Question d'usage → issue avec le label `question`.
- Vulnérabilité → **jamais** d'issue publique, voir [[Security]].
- Suivi du MVP : [Project 1](https://github.com/orgs/born2tofound/projects/1).

## Où demander

[`SUPPORT.md`](https://github.com/born2tofound/.github/blob/main/SUPPORT.md)
liste les documents de référence et le canal pour chaque demande. Le
comportement attendu est décrit dans le
[`CODE_OF_CONDUCT.md`](https://github.com/born2tofound/.github/blob/main/CODE_OF_CONDUCT.md)
(Contributor Covenant 2.1) : critiquer le code, jamais la personne.

Pour éditer cette documentation, voir [[Wiki-Contributing]].
