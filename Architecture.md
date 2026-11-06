# Architecture

Trois conteneurs, deux images applicatives, un volume Mongo. Le dépôt
`btbf-platform` orchestre ; le code vit dans `btbf-front` et `btbf-api`.

## Vue d'ensemble

```mermaid
flowchart LR
  B["Navigateur"] -->|"HTTPS"| C["Caddy<br/>btbf.cleeryy.cloud"]
  C -->|"obiwan:3005"| F["front<br/>Next.js :3000"]
  F -->|"fetch serveur<br/>BTBF_API_URL=http://api:80"| A["api<br/>FastAPI :80"]
  A -->|"AsyncMongoClient"| M[("mongo :27017<br/>volume mongo-data")]
  B -->|"GET /api/health"| F
  F -->|"Set-Cookie btbf_session<br/>httpOnly"| B
```

| Service | Image | Port interne | Rôle |
| --- | --- | --- | --- |
| `front` | `ghcr.io/born2tofound/btbf-front` | 3000 | vitrine + console Next.js |
| `api` | `ghcr.io/born2tofound/btbf-api` | 80 | FastAPI et accès Mongo |
| `mongo` | `mongo:8.0` | 27017 | persistance |

En local, `compose.dev.yaml` construit les images depuis les submodules ; en
production, `compose.yaml` les tire de GHCR.

## Flux d'une requête

Le navigateur ne connaît jamais l'URL de l'API. Une page de la console est un
Server Component :

1. le navigateur demande `/{fr|en}/app/...` au front ;
2. `src/proxy.ts` pose la locale et vérifie la **présence** du cookie de
   session ;
3. le layout de la console appelle `requireSession()`, qui valide le jeton
   auprès de `GET /auth/me` (délai maximal 5 s) ;
4. la page appelle `getApi()`, qui exécute un `fetch` serveur vers
   `${BTBF_API_URL}` avec `Authorization: Bearer <jwt>` ;
5. l'API suit la chaîne **Route → Service → Repository** et lit Mongo ;
6. la réponse remonte en JSON `camelCase`, rendue côté serveur.

Côté navigateur, seuls `/api/health` et `/api/auth/*` sont appelés en
same-origin : la route serveur interroge l'API et renvoie un `HealthStatus`.
Aucun CORS n'est nécessaire pour la console.

## Chaîne interne de l'API

```text
app/routes/        HTTP : chemin, statut, dépendances, modèle de réponse
      │
      ▼
app/services/      logique métier, erreurs de domaine
      │
      ▼
app/repositories/  seule couche qui parle à MongoDB
      │
      ▼
app/models/        contrats Pydantic (extra="forbid", alias camelCase)
```

| Couche | Responsabilité | Interdit |
| --- | --- | --- |
| `routes/` | surface HTTP, validation Pydantic | règle métier, appel Mongo |
| `services/` | logique, orchestration, erreurs de domaine | accès direct au driver |
| `repositories/` | requêtes Mongo, index, compteurs | exposer un document brut |
| `models/` | contrat JSON, enums fermés, bornes | fuite d'un hash ou d'un document |

Les services sont construits **une fois** dans le `lifespan` de `app/main.py`,
stockés sur `app.state` et injectés par `app/dependencies.py` ; aucun n'est
importé depuis une variable globale de module.

Au démarrage, l'API : `ping` Mongo (échec = arrêt du boot) ; crée les index
(unicité `id`/`reference`/`email`, tri par date, TTL audit) ; charge le seed si
`SEED_DEMO=true` et collection vide ; synchronise les compteurs `inv-XXX`,
`BTBF-YYYY-XXXX`, `alert-XXX`, `usr-XXX` ; crée les comptes de démo si
`DEMO_PASSWORD` est fourni ; démarre le scheduler CTI si `CTI_ENABLED=true`.

## Pourquoi deux images et Mongo

Un conteneur unique devrait faire cohabiter Node 22 et Python 3.13 : deux
runtimes, deux utilisateurs, deux cycles de vie et deux jeux de signaux. Deux
images séparées :

- ont des caches de build indépendants (une modification du front ne
  reconstruit pas l'API) ;
- portent chacune leur `HEALTHCHECK` et leur cycle de release ;
- peuvent évoluer et être remplacées séparément.

MongoDB est un service à part : volume nommé, healthcheck `mongosh`, jamais
publié en production. Le front attend `api` healthy, qui attend `mongo`
healthy — un échec Mongo empêche donc le front de démarrer, volontairement.

## Session côté front (BFF)

Le front joue le rôle de Backend For Frontend :

- `POST /api/auth/login` relaie `POST {BTBF_API_URL}/auth/login`, pose le JWT
  dans le cookie `btbf_session` (`httpOnly`, `SameSite=Lax`, `Path=/`,
  `Secure` par défaut, `Max-Age` = `expiresIn`) et ne renvoie que `{ user }` ;
  le jeton n'apparaît ni dans la réponse JSON, ni dans un log, ni dans le
  JavaScript du navigateur ;
- `POST /api/auth/logout` efface le cookie et vérifie `Origin` quand il est
  présent ;
- le proxy ne fait qu'une vérification de **présence** ; la validation réelle
  (`/auth/me`) est refaite à chaque requête, sans cache.

Conséquence : un cookie présent mais invalide est détecté par
`requireSession()`, qui redirige avec `expired=1` pour éviter une boucle
`/app` ⇄ `/login`.

## Comportement en panne

| Panne | Conséquence |
| --- | --- |
| Mongo indisponible | API : 503 sur `/health` ; le front ne démarre pas (`depends_on`) |
| API indisponible | le front déjà lancé répond `degraded` sur `/api/health` ; la console affiche une erreur, pas de bascule silencieuse en mock |
| GHCR inaccessible | `docker compose pull` échoue ; vérifier le PAT `read:packages` |
| Mot de passe Mongo changé | mettre à jour l'utilisateur dans Mongo ou recréer le volume (avec sauvegarde) |

Détails : [[Deployment]], [[API]], [[Frontend]].
