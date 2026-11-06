# API

API FastAPI de BornToBeFound. Contrat : JSON `camelCase`, dates ISO 8601 UTC
suffixées `Z`, champs inconnus refusés (422), scores bornés 0–100, enums
fermés.

## Base URL

Local : `http://127.0.0.1:8000`. Compose / Dokploy : `http://api:80`, vue
**depuis le serveur Next** (`BTBF_API_URL`). Swagger : `/docs`, `/openapi.json`
et `/redoc`, publics. Seule l'URL du front est publiée dans la démo
(`https://btbf.cleeryy.cloud`) : le navigateur n'appelle jamais l'API
directement, aucun CORS n'est requis pour la console. Un domaine API séparé
reste possible pour Swagger (voir [[Deployment]]).

## Authentification

`POST /auth/login` avec `{email, password}` : l'API normalise l'e-mail, vérifie
le mot de passe (Argon2id) et refuse un compte désactivé. Réponse :
`{accessToken, tokenType: "bearer", expiresIn, user}`. Le client envoie ensuite
`Authorization: Bearer <accessToken>` sur `/investigations*`, `/alerts*` et
`/stats`. À chaque requête, le jeton est décodé **puis le compte est relu en
base** : une désactivation prend effet immédiatement ; le claim `email` doit
correspondre au compte, `role` est validé mais informatif.

JWT HS256, claims `sub`, `email`, `role`, `iss` (`btbf-api`), `iat`, `exp`.
Durée de vie : `ACCESS_TOKEN_TTL_MINUTES`, **60 minutes** par défaut. Aucun
refresh token ni liste de révocation : `POST /auth/logout` répond 204 et
n'invalide rien côté serveur.

Erreurs : `401 unauthorized` (identifiants faux, jeton absent ou invalide),
`403 forbidden` (compte désactivé).

## Endpoints

| Méthode | Chemin | Auth | Paramètres / corps | Réponse |
| --- | --- | --- | --- | --- |
| `POST` | `/auth/login` | non | `{email, password}` | `LoginResponse` |
| `GET` | `/auth/me` | oui | — | `PublicUser` |
| `POST` | `/auth/logout` | oui | — | 204, aucun corps |
| `GET` | `/health` | non | — | `{status:"ok", database:"ok"}` |
| `GET` | `/stats` | oui | — | `WorkspaceStats` |
| `GET` | `/investigations` | oui | `q?` (≤ 200 car., sous-chaîne insensible à la casse), `status?` | `Investigation[]`, plus récents d'abord |
| `GET` | `/investigations/{id}` | oui | — | `Investigation`, 404 si absent |
| `POST` | `/investigations` | oui | `CreateInvestigationInput` | 201 `Investigation` |
| `GET` | `/alerts` | oui | — | `ThreatAlert[]`, plus récentes d'abord |
| `GET` | `/alerts/{id}` | oui | — | `ThreatAlert` |
| `PATCH` | `/alerts/{id}` | oui | `{status: "new"\|"triaged"\|"mitigated"}` | `ThreatAlert` |

`status` accepte `running`, `complete`, `flagged`, `archived`. Aucune
pagination : les listes renvoient toutes les lignes (jeu de démo borné), voir
[[Roadmap]].

## Formes de réponse

**`Investigation`** — `id` (`inv-001`), `reference` (`BTBF-2026-0142`),
`subject`, `status`, `riskScore` 0–100, `confidence` 0–100, `summary`,
`createdAt`, `updatedAt`, `owner`, `findings[]`, `sources[]`, `timeline[]`,
`tags[]`, `demo: true`. `subject` : `fullName`, `role`, `email`, `phone?`,
`username`, `location`, `aliases`.

- `sources[]` : `id` (`SRC-08`), `name`, `domain`, `category`
  (`social`|`professional`|`web`|`press`|`registry`|`leak`), `title`, `url`
  (`example.com`), `excerpt`, `confidence`, `verified`, `collectedAt`.
- `findings[]` : `id`, `severity` (`low`|`medium`|`high`|`critical`), `title`,
  `detail`, `sourceIds[]`, `confirmed`. `timeline[]` : `id`, `at`, `kind`
  (`collection`|`correlation`|`verification`|`alert`|`review`), `label`,
  `detail`.
- **`CreateInvestigationInput`** : `fullName` (requis, non blanc, ≤ 200),
  `email?`, `username?`, `role?` — dossier produit déterministe et fictif.
- **`ThreatAlert`** : `id` (`alert-031`), `reference` (`CTI-2026-031`),
  `severity`, `title`, `summary`, `source`, `indicator?`, `publishedAt`,
  `status`, `tags[]`, `relatedInvestigationIds[]`.
- **`WorkspaceStats`** : `openInvestigations`, `completedThisMonth`,
  `flaggedProfiles`, `activeAlerts`, `avgResolutionHours`,
  `weeklyInvestigations[7]`, `weeklyAlerts[7]`, `sourceCoverage[]`,
  `lastUpdated`. Fenêtres ancrées sur l'enregistrement le plus récent, pas sur
  l'horloge, pour que la démo reste lisible.
- **`PublicUser`** : `id`, `email`, `displayName`, `role` (`analyst`|`admin`).

## Exemple `curl`

```bash
TOKEN=$(curl -s -X POST http://127.0.0.1:8000/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"email":"analyste@btbf.demo","password":"<DEMO_PASSWORD>"}' \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["accessToken"])')

curl -s http://127.0.0.1:8000/investigations -H "Authorization: Bearer $TOKEN"
```

## Erreurs

Enveloppe stable, jamais de stack trace ni de chaîne de connexion :

```json
{"error": "unauthorized", "message": "Jeton d'accès invalide ou expiré."}
```

| Statut | Usage |
| --- | --- |
| 200 / 201 / 204 | lecture, création, déconnexion |
| 401 | jeton absent ou invalide ; identifiants faux |
| 403 / 404 | compte désactivé / ressource inconnue |
| 422 / 503 | corps ou paramètre invalide / Mongo indisponible |

## Seed, audit, CTI

- **Seed** : `app/db/seed_data.json`, 8 dossiers et 8 alertes fictifs, chargé
  seulement si `SEED_DEMO=true` et collection vide, sans écraser une ligne ;
  compteurs resynchronisés sur le maximum.
- **Audit** : une ligne par appel authentifié et par tentative de connexion
  (`action`, `method`, `path` sans query string, `statusCode`, `actorId`,
  `actorEmail`, `role`, `ip`, `userAgent`, `durationMs`, `at`). Exclus :
  `/health`, `/docs`, `/openapi.json`, `/redoc`, `/auth/login`, `/auth/logout`.
  Jamais stockés : mot de passe, jeton, `Authorization`, corps. TTL 90 jours.
- **CTI** : `app/jobs/cti.py`, actif si `CTI_ENABLED=true`. Chaque tick
  (`CTI_INTERVAL_SECONDS`, 900 s) insère au plus une alerte du catalogue
  `CTI-2026-101`…`CTI-2026-106` absente, puis met à jour `system_state`
  (`_id: "cti"`). Idempotent par référence ; mono-processus.
