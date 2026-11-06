# Deployment

Le déploiement de référence est **Dokploy** (obiwan, CT 205) : `compose.yaml`
décrit deux images GHCR, un volume Mongo et la route Caddy.

## Images GHCR

| Image | Dépôt source | Port |
| --- | --- | --- |
| `ghcr.io/born2tofound/btbf-front` | `btbf-front` | 3000 |
| `ghcr.io/born2tofound/btbf-api` | `btbf-api` | 80 |

Chaque dépôt publie à chaque push sur `main`, sur un tag `v*` ou manuellement :
`main`, `sha-<commit>`, `latest`, numéro de version. **Piège** :
`metadata-action` retire le `v` — un tag Git `v0.4.0` produit l'image `0.4.0`,
à utiliser dans `BTBF_TAG` sous cette forme (`0.4.0`, `sha-<commit>`, `latest`).

Les packages sont **privés** : `docker login ghcr.io` avec un PAT classic
`read:packages`, ou packages rendus publics. Une GitHub App Dokploy sert à
cloner le dépôt, **pas** à authentifier GHCR.

## Application Dokploy

| Élément | Valeur |
| --- | --- |
| Application | `btbf-app-dajhjc` (projet `btbf`), type Docker Compose, build désactivé |
| Source | `born2tofound/btbf-platform`, branche `main`, compose `compose.yaml` |
| Compose ID | `tYbif1rk-cnDWguzpGSL1` |
| Port hôte | `3005` → conteneur `3000` |

`compose.yaml` ne référence que des images publiées : les submodules ne sont pas
nécessaires au déploiement.

## Variables

À renseigner dans l'environnement Dokploy, jamais dans un fichier versionné.

| Variable | Rôle | Obligatoire |
| --- | --- | --- |
| `BTBF_TAG` | tag Docker déployé (`latest`, `0.4.0`, `sha-…`) | non (`latest`) |
| `BTBF_DATA_MODE` | `live` (API) ou `mock` (fixtures) | non (`live`) |
| `SEED_DEMO` | charge les 8 dossiers / 8 alertes si la base est vide | non (`true`) |
| `SITE_URL` | URL publique du front (metadata) | recommandé |
| `FRONT_PORT` | port hôte du front | non (`3000`) |
| `MONGO_ROOT_USER` | utilisateur root Mongo | non (`btbf`) |
| `MONGO_ROOT_PASSWORD` | mot de passe root Mongo, URL-safe ou percent-encodé | **oui** |
| `MONGO_DB_NAME` | base applicative | non (`btbf`) |
| `BACKEND_CORS_ORIGINS` | origines autorisées à appeler l'API, tableau JSON | non |
| `JWT_SECRET` | secret HS256, ≥ 32 caractères (`openssl rand -hex 48`) | **oui** |
| `ACCESS_TOKEN_TTL_MINUTES` | durée de vie du jeton | non |
| `DEMO_PASSWORD` | mot de passe des comptes de démo ; vide = pas de comptes | recommandé |
| `CTI_ENABLED` | active le scheduler d'alertes fictives | non (`true`) |
| `CTI_INTERVAL_SECONDS` | intervalle entre deux ticks | non (`900`) |

`MONGO_ROOT_PASSWORD` est inséré dans `MONGODB_URL` : éviter `@`, `:`, `/` ou
les percent-encoder. Changer `JWT_SECRET` invalide tous les jetons ; un
`DEMO_PASSWORD` vide ne crée aucun compte, et un compte existant n'est jamais
réécrit. Divergence connue : le défaut **applicatif** de
`ACCESS_TOKEN_TTL_MINUTES` est 60, tandis que `compose.yaml` et `.env.example`
retiennent 480 — la valeur déployée est celle de Dokploy, à confirmer.

## Déployer

```bash
docker compose --env-file .env -f compose.yaml pull
docker compose --env-file .env -f compose.yaml up -d
```

Dans Dokploy : **Deploy**, puis suivre l'ordre `mongo` → `api` → `front`
healthy.

## Healthchecks

| Service | Test | Intervalle / timeout / retries / start |
| --- | --- | --- |
| `mongo` | `mongosh --eval 'db.adminCommand({ping:1}).ok'` | 10 s / 5 s / 12 / 20 s |
| `api` | `python -c "urllib.request.urlopen('http://127.0.0.1:80/health')"` | 15 s / 5 s / 8 / 15 s |
| `front` | `wget -q -O /dev/null http://127.0.0.1:3000/fr` | 30 s / 5 s / 3 / 20 s |

`depends_on` impose l'ordre Mongo → API → front : un échec Mongo empêche le
front de démarrer.

## Route publique

```caddyfile
@btbf host btbf.cleeryy.cloud
handle @btbf {
	reverse_proxy obiwan:3005
	encode zstd gzip
}
```

Source : `sites/public/btbf.caddy` du dépôt de configuration Caddy. L'API n'est
pas publiée : le front l'appelle par le réseau interne (`http://api:80`) ; un
domaine API séparé reste possible pour Swagger.

## Mettre à jour et revenir en arrière

1. Merger la PR ; le workflow `publish` pousse `main` et `sha-*`.
2. Créer un tag Git `vX.Y.Z` ; l'image sort en `X.Y.Z` et `sha-*`.
3. Bumper `BTBF_TAG` dans Dokploy, les pointeurs de submodules si nécessaire, puis redéployer.

Rollback : choisir un tag précédent (`sha-<commit>` ou `X.Y.Z`), mettre à jour
`BTBF_TAG`, redéployer. Le volume `mongo-data` n'est pas supprimé par un
redéploiement ; ne jamais le supprimer sans sauvegarde.

## Piège Dokploy

L'environnement Compose est stocké **chiffré** (`enc:v1`) dans la base Dokploy.
Ne jamais éditer ce fichier directement : passer par l'interface ou l'API
Dokploy, qui rechiffre la valeur — une écriture manuelle casse l'application.

## Checklist après déploiement

- [ ] `curl -fsS https://btbf.cleeryy.cloud/api/health` → `status: ok`,
      `database: ok`, `source: live`, et `/fr` répond 200
- [ ] connexion avec `analyste@btbf.demo` et le `DEMO_PASSWORD` du déploiement
- [ ] la console affiche 8 dossiers et 8 alertes (`demo: true`)
- [ ] une ligne d'audit apparaît après la connexion (voir [[Operations]])
- [ ] `docker compose ps` : trois services `healthy`, logs sans erreur
