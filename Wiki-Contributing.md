# Wiki Contributing

Cette page décrit comment alimenter **ce wiki**. Les règles de code (branches,
commits, PR) sont dans [[Contributing]] ; ici, on ne parle que de documentation.

## Qui peut éditer

Le wiki appartient au dépôt qui l'héberge. Toute personne ayant le **droit
d'écriture** sur ce dépôt peut créer et modifier une page ; les autres peuvent
ouvrir une issue avec le contenu proposé. Un membre de l'organisation sans
droit d'écriture doit demander l'accès à un mainteneur.

## Créer une page

1. Onglet **Wiki** du dépôt.
2. **New page**.
3. Titre = nom de fichier en anglais, mots séparés par des tirets
   (`Getting-Started`, pas `Démarrer` ni `getting started`).
4. Coller le modèle ci-dessous, remplacer le contenu.
5. **Save page**, puis mettre à jour `_Sidebar.md`.

Une page existe dès l'enregistrement : pas de brouillon côté GitHub. Pour un
contenu long ou discuté, préparer le Markdown dans une branche ou une issue
avant de publier.

## Nommer les pages

| Règle | Exemple |
| --- | --- |
| Anglais, Title-Case, tirets | `Wiki-Contributing` |
| Pas d'accents, pas d'espaces, pas de slash | `Operations` |
| Un sujet par page | `Deployment`, pas `Deploy-And-Ops` |
| Référencer avec des doubles crochets | `[[Getting-Started]]` |

Le nom du fichier devient l'URL : le renommer casse les liens existants. En cas
de renommage, corriger tous les `[[…]]` et `_Sidebar.md` dans le même passage.

## Mettre à jour la navigation

`_Sidebar.md` est la seule source de navigation. Après ajout, suppression ou
renommage :

```markdown
### Comprendre
- [[Architecture]]
- [[API]]
- [[Nouvelle-Page]]
```

Garder les trois groupes existants (**Découvrir**, **Comprendre**,
**Contribuer**) et l'ordre alphabétique ou logique à l'intérieur. `_Footer.md`
reste une seule ligne.

## Règles de style

- **Français d'abord**, noms de pages en anglais. Le code, les chemins, les
  variables et les messages d'erreur restent dans leur langue d'origine.
- **Faits uniquement.** Chaque affirmation technique doit être traçable à un
  fichier du dépôt, à un document de référence ou à la démo. En cas de doute,
  écrire « à confirmer » plutôt qu'inventer.
- **Aucun secret** : ni mot de passe, ni token, ni clé, ni chaîne de connexion,
  ni valeur réelle d'environnement. Citer le **nom** de la variable, jamais sa
  valeur.
- **Pas de marketing**, pas d'emoji, pas de métrique inventée, pas de
  superlatif.
- Tableaux pour les variables, endpoints et états ; Mermaid uniquement dans
  [[Architecture]] ; blocs de code avec langage (`bash`, `json`, `ts`,
  `caddyfile`).
- Liens internes en `[[Page]]`, liens de dépôt en URL absolue ou relative.
- 40 à 120 lignes par page ; `Home` reste ≤ 120. Une page trop longue se
  découpe.
- Titre `#` unique en haut, sections `##`, pas de sommaire manuel.

## Relire

- Correction de typo ou de lien : édition directe acceptée.
- Page nouvelle ou changement de fond : demander une relecture à un mainteneur
  (issue ou fil de discussion) avant de la considérer stable.
- Un changement de comportement documenté doit être publié **en même temps**
  que la PR qui le code, pas après.
- Signaler une page obsolète avec une issue : préciser la page, la phrase et la
  source qui contredit.

## Modèle à copier

````markdown
# Titre de la page

Une phrase qui dit de quoi parle la page et pour qui.

## Section

Fait vérifiable, avec sa source quand elle n'est pas évidente.

| Colonne | Rôle |
| --- | --- |
| `VARIABLE` | ce qu'elle fait, jamais sa valeur |

```bash
commande --exemple
```

## Voir aussi

- [[Page-Liee]]
- [`fichier.md`](https://github.com/born2tofound/...)
````

Supprimer les sections inutiles plutôt que les remplir. Une page courte et
exacte vaut mieux qu'une page complète et fausse.
