# Getting Started

Deux façons de lancer le projet : la **stack complète** via `btbf-platform`
(recommandé), ou **chaque dépôt séparément** pour développer.

## Prérequis

| Outil | Version | Nécessaire pour |
| --- | --- | --- |
| Git + accès SSH GitHub | — | cloner les dépôts privés |
| Docker + Compose | récent | Mongo, stack complète |
| Node.js | 22 | front Next.js |
| pnpm | 9.15.0 (`corepack enable`) | front |
| Python | 3.13 | API |

Le front et l'API sont les seuls services à connaître leurs propres variables :
voir [[Frontend]] et [[API]].

## Option A — stack complète (platform)

```bash
git clone --recurse-submodules git@github.com:born2tofound/btbf-platform.git
cd btbf-platform
cp .env.example .env
docker compose -f compose.dev.yaml up --build
```

| Service | URL |
| --- | --- |
| Front | <http://localhost:3000> |
| API (Swagger) | <http://localhost:8000/docs> |
| MongoDB | `127.0.0.1:27017` (sans auth, réseau local) |

Le compose de dev **construit** les images depuis les submodules. **Réserve** :
le service `api` de `compose.dev.yaml` ne transmet pas `JWT_SECRET` ni
`DEMO_PASSWORD` (auth ajoutée après) ; l'API refuse alors de démarrer. En
attendant un correctif, démarrer `mongo` avec ce compose puis l'API et le front
nativement (options B et C), ou ajouter les variables au service `api`. Pour du
hot reload, lancer `pnpm dev` et `uvicorn --reload` nativement.

Après un clone classique, récupérer les submodules :

```bash
git submodule update --init --recursive
```

## Option B — API seule

```bash
python3.13 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt -r requirements-dev.txt
cp .env.example .env
docker compose up -d mongo
uvicorn app.main:app --reload
```

Sous Windows : `py -3.13 -m venv .venv` puis `.venv\Scripts\activate`.

L'API **refuse de démarrer** si Mongo est injoignable ou si une variable
obligatoire manque. C'est volontaire : pas de repli silencieux.

Variables minimales à renseigner dans `btbf-api/.env` :

- `BACKEND_CORS_ORIGINS`, `MONGODB_URL`, `MONGODB_DB_NAME` — aucune valeur par
  défaut ;
- `JWT_SECRET` — 32 caractères minimum, généré avec `openssl rand -hex 48` ;
  une valeur d'exemple (`change-me`, `example`, `<…>`) arrête le boot ;
- `SEED_DEMO=true` pour charger le jeu fictif ;
- `DEMO_PASSWORD` non vide pour créer les deux comptes de démonstration.

## Option C — front seul

```bash
pnpm install
cp .env.example .env.local
pnpm dev
```

<http://localhost:3000> redirige vers `/fr`. `.env.example` pointe sur
`http://127.0.0.1:8000` et pose `BTBF_DATA_MODE=mock` : la console est
utilisable sans API. Pour lire l'API réelle, passer `BTBF_DATA_MODE=live` (voir
[[Frontend]]).

## Seed et première connexion

Le seed est **opt-in** et **idempotent** :

- `SEED_DEMO=true` insère 8 dossiers (`inv-001`…`inv-008`) et 8 alertes
  (`CTI-2026-031`…`CTI-2026-038`) uniquement si les collections sont vides ;
- les comptes `analyste@btbf.demo` et `admin@btbf.demo` ne sont créés que si
  `SEED_DEMO=true` **et** `DEMO_PASSWORD` est non vide ; un compte existant
  n'est jamais réécrit.

Connexion : `http://localhost:3000/fr/login`, e-mail `analyste@btbf.demo`,
mot de passe = valeur de `DEMO_PASSWORD`.

## Pièges courants

| Symptôme | Cause probable |
| --- | --- |
| `pnpm install` échoue | Node ≠ 22 ou pnpm ≠ 9.15 ; la CI utilise `--frozen-lockfile` |
| L'API ne démarre pas | Mongo absent, `JWT_SECRET` trop court ou ressemblant à un exemple (le `.env.example` de `btbf-platform` en contient un : générer `openssl rand -hex 48`) |
| 401 sur toutes les routes métier | jeton absent/expiré (60 min par défaut), ou compte désactivé (403) |
| La console redirige vers `/login` en boucle | cookie `btbf_session` mort : `requireSession` pose `expired=1` pour casser la boucle ; se reconnecter |
| Le cookie n'est pas posé en HTTP local | `Secure` est actif par défaut ; utiliser `NODE_ENV=development` ou `BTBF_INSECURE_COOKIES=true` |
| `docker compose pull` renvoie `unauthorized` | packages GHCR privés : PAT `read:packages` et `docker login ghcr.io` |
| Image introuvable avec `BTBF_TAG=v0.4.0` | le tag Docker perd le `v` : utiliser `0.4.0`, `sha-<commit>` ou `latest` |
| Les modifications d'un submodule sont ignorées | un submodule pointe un **commit**, pas une branche : commiter dans le dépôt applicatif puis bumper le pointeur |

## Vérifier avant de pousser

| Dépôt | Commande |
| --- | --- |
| `btbf-api` | `bash scripts/prepush.sh` (ruff → pytest) |
| `btbf-front` | `bash scripts/prepush.sh` (lint → typecheck → build) |
| `btbf-platform` | `bash scripts/prepush.sh` (config Compose + lint YAML) |

Suite : [[Architecture]] pour comprendre les flux, [[API]] pour appeler les
routes.
