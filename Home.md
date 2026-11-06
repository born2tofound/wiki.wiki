# BornToBeFound — wiki

BornToBeFound est une plateforme **OSINT de background check pour le
recrutement**, complétée par une **Threat Intelligence** qui émet des alertes.
Elle reconstitue le dossier public d'un candidat à partir de sources ouvertes :
collecte, recoupement, datation, puis revue humaine signée.

Le produit ne vend pas un score magique : le score ouvre une conversation, avec
ses sources. Projet annuel ESGI 2026, Toulouse.

**Démo live** : <https://btbf.cleeryy.cloud>

## Les trois dépôts

| Dépôt | Rôle | Stack |
| --- | --- | --- |
| [`btbf-front`](https://github.com/born2tofound/btbf-front) | Vitrine et console d'investigation | Next.js 16, TypeScript, Tailwind v4, shadcn/ui, beUI |
| [`btbf-api`](https://github.com/born2tofound/btbf-api) | API, domaine et persistance | FastAPI, Python 3.13, MongoDB 8 |
| [`btbf-platform`](https://github.com/born2tofound/btbf-platform) | Submodules, Compose, déploiement | Docker, GHCR, Dokploy |

`btbf-platform` épingle un commit de chaque dépôt applicatif : c'est le point
d'entrée pour lancer la stack complète. Voir [[Architecture]] et
[[Getting-Started]].

## Stack en un coup d'œil

```text
navigateur ── HTTPS ── Caddy ── front Next.js :3000 ── HTTP ── api FastAPI :80 ── MongoDB :27017
```

- **Front** : Next.js 16 App Router, React 19, rendu serveur, BFF `/api/auth/*`
  et `/api/health`, cookie de session httpOnly.
- **API** : FastAPI, Pydantic v2 strict, `pymongo` asynchrone, chaîne
  Route → Service → Repository, JWT HS256, audit MongoDB.
- **Données** : MongoDB 8, base `btbf`, volume persistant.
- **Images** : `ghcr.io/born2tofound/btbf-front` et
  `ghcr.io/born2tofound/btbf-api`, déployées par Dokploy via `compose.yaml`.

## État

| Brique | État | Version |
| --- | --- | --- |
| Console authentifiée, login/logout, session | livrée | front `0.4.0` |
| API métier (investigations, alertes, stats) | livrée | api `0.3.0` |
| Audit des appels authentifiés (TTL 90 j) | livrée | api `0.3.0` |
| Scheduler CTI (une alerte fictive par tick) | livrée | api `0.3.0` |
| Compose prod + dev, Dokploy, Caddy | livré | platform `0.4.0` |
| Pagination, RBAC, rate limiting, révocation | à faire | voir [[Roadmap]] |

Les données servies par la démo sont **fictives** (`demo: true`, URLs
`example.com`). Le projet ne traite pas de données personnelles réelles.

## Par où commencer

- Nouveau sur le projet : [[Getting-Started]], puis [[Architecture]].
- Comprendre le contrat HTTP : [[API]] et [[Frontend]].
- Déployer ou diagnostiquer : [[Deployment]] et [[Operations]].
- Contribuer : [[Contributing]] et [[Wiki-Contributing]].
- Questions courantes : [[FAQ]] · vocabulaire : [[Glossary]].

## Principes

- **Sources ouvertes uniquement** : pas d'accès privé, pas de contournement.
- **Revue humaine** : aucune décision automatisée sur un candidat.
- **Traçabilité** : chaque conclusion cite ses sources et sa date.
- **Vie privée** : droit de réponse, suppression, journal d'audit.
- **Démonstration honnête** : les données de la démo sont fictives.

## Comptes de démonstration

| E-mail | Rôle |
| --- | --- |
| `analyste@btbf.demo` | `analyst` |
| `admin@btbf.demo` | `admin` |

Le mot de passe est celui de la variable `DEMO_PASSWORD` du déploiement. Il
n'est jamais versionné : voir [[Deployment]].

## Liens utiles

- Organisation : <https://github.com/born2tofound>
- Méthode de travail : [`CONTRIBUTING.md`](https://github.com/born2tofound/.github/blob/main/CONTRIBUTING.md)
- Sécurité : [`SECURITY.md`](https://github.com/born2tofound/.github/blob/main/SECURITY.md)
- Suivi du MVP : [Project 1](https://github.com/orgs/born2tofound/projects/1)
