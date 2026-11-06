# Operations

Exploitation courante de la stack déployée : santé, logs, Mongo, audit, CTI.
Pour déployer, voir [[Deployment]] ; pour les limites de sécurité, [[Security]].

## Santé

| Sonde | Réponse attendue |
| --- | --- |
| `GET https://btbf.cleeryy.cloud/api/health` (front, same-origin) | `{status, database, latencyMs?, source, checkedAt}` |
| `GET http://api:80/health` (API, réseau interne) | `200 {"status":"ok","database":"ok"}` ou `503` |

`/api/health` renvoie `status: "ok"` seulement si l'API et sa base répondent
`ok` ; sinon `degraded`, avec `source: "mock"` en fixtures et `"live"` sinon.
La route ne lève jamais : une API injoignable produit un `degraded`, pas un
500.

```bash
curl -fsS https://btbf.cleeryy.cloud/api/health
docker compose --env-file .env -f compose.yaml ps
```

## Logs

```bash
docker compose --env-file .env -f compose.yaml logs -f api
docker compose --env-file .env -f compose.yaml logs -f front
docker compose --env-file .env -f compose.yaml logs --tail=200 mongo
```

- Driver `json-file`, rotation `max-size: 10m`, `max-file: 3` par service.
- L'API logue en `INFO` avec `pid` : `%(asctime)s [pid=%(process)d] …`.
- Un échec d'insertion d'audit apparaît dans les logs applicatifs **sans**
  faire échouer la requête auditée : une ligne d'audit manquante est possible,
  le log est la trace de repli.
- Aucun log ne doit contenir de jeton, mot de passe ou en-tête
  `Authorization`.

## Accès Mongo

Le port Mongo n'est pas publié en production. Passer par le conteneur :

```bash
docker compose --env-file .env -f compose.yaml exec mongo sh -c \
  'mongosh -u "$MONGO_INITDB_ROOT_USERNAME" -p "$MONGO_INITDB_ROOT_PASSWORD" \
  --authenticationDatabase admin btbf'
```

Base `btbf`, collections : `investigations`, `alerts`, `users`, `audit_logs`,
`system_state`. Index notables : unicité `id` / `reference` / `email`, tri
`updatedAt`, TTL `audit_logs.at` à 90 jours.

## Requêtes d'audit

```javascript
// Dernières connexions
db.audit_logs.find({ action: "auth.login" }).sort({ at: -1 }).limit(10)

// Tentatives refusées (bourrage d'identifiants)
db.audit_logs.find({ action: "auth.login_failed" }).sort({ at: -1 }).limit(20)

// Volume des dernières 24 h
db.audit_logs.countDocuments({ at: { $gte: new Date(Date.now() - 86400000) } })
```

`path` ne contient jamais la query string. `ip` est le pair direct, ou le
premier saut de `X-Forwarded-For` si le pair est privé — fiabilité conditionnée
à la configuration du proxy (voir [[Security]]).

## Scheduler CTI

```javascript
db.system_state.findOne({ _id: "cti" })   // { lastRunAt, emitted }
db.alerts.countDocuments()                 // alertes présentes
```

- Actif seulement si `CTI_ENABLED=true`.
- Un tick toutes les `CTI_INTERVAL_SECONDS` (900 s par défaut) insère **au plus
  une** alerte du catalogue `CTI-2026-101` à `CTI-2026-106`.
- Idempotent par référence (index unique) : perdre `system_state` ne duplique
  rien. Catalogue épuisé : `lastRunAt` continue d'avancer, `emitted` stagne.
- **Mono-processus** : avec plusieurs workers uvicorn, chaque worker lance son
  scheduler. Ne pas scaler l'API horizontalement sans externaliser la tâche.

## Sauvegardes et rétention

Rétention : `audit_logs` 90 jours (TTL), dossiers, alertes et comptes sans purge
automatique. Un redéploiement ne supprime pas le volume `mongo-data` ; ne
jamais le supprimer sans sauvegarde. Aucune sauvegarde automatique n'est
décrite dans les dépôts : la politique (fréquence, cible, test de restauration)
reste **à confirmer** — tant qu'elle n'existe pas, le volume est le seul
exemplaire.

## Checklist d'incident

1. `curl -fsS .../api/health` : `ok`, `degraded` ou erreur réseau ?
2. `docker compose ps` : quel service n'est pas `healthy` ?
3. `logs api` : erreur Mongo, configuration, ou exception au démarrage ?
4. `logs mongo` : volume plein, authentification refusée, corruption ?
5. Un déploiement récent ? Comparer `BTBF_TAG` et revenir au tag précédent
   ([[Deployment]]).
6. Connexions suspectes ? Compter `auth.login_failed` sur 24 h ; il n'existe
   pas encore de rate limiting.
7. CTI silencieux ? Vérifier `CTI_ENABLED` et `system_state.lastRunAt`.
8. Après correction : refaire un login, vérifier la ligne d'audit, puis
   `/api/health`.
9. Ne jamais supprimer le volume Mongo pour « repartir propre » sans
   sauvegarde.

## Limites d'exploitation

- Une seule instance : pas de répartition de charge, pas de scheduler
  distribué.
- La validation de session appelle `GET /auth/me` à chaque requête de console :
  la charge suit le trafic.
- Le mode `mock` garde son état en mémoire du processus Next : non partagé
  entre instances, perdu au redémarrage.
- Pas de métriques ni de traces structurées ; l'observabilité se limite aux
  logs et à `/health` (voir [[Roadmap]]).
