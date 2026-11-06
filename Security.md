# Security

Comportement **réellement implémenté**, limites comprises. Voir aussi
[[Deployment]] pour les secrets d'exploitation.

## Authentification

| Élément | Choix |
| --- | --- |
| Jeton | JWT **HS256** (`PyJWT`), algorithmes restreints à HS256 |
| Claims | `sub`, `email`, `role`, `iss` (`btbf-api`), `iat`, `exp` |
| Durée de vie | `ACCESS_TOKEN_TTL_MINUTES`, **60 min** par défaut |
| Mot de passe | **Argon2id** via `pwdlib`, jamais renvoyé ni journalisé |
| Compte | relu en base à **chaque** requête |
| Révocation | aucune liste ; rotation du secret ou désactivation du compte |

La signature impose `iss`, `exp`, `iat`, `sub` ; un jeton `alg=none`, RS256 ou
signé avec un autre secret reçoit le même 401. Le claim `email` doit
correspondre au compte relu — un changement d'adresse invalide les jetons en
circulation. Le claim `role` est validé mais **jamais comparé** : la ligne en
base fait foi.

`JWT_SECRET` est obligatoire, **32 caractères minimum**, et une valeur qui
ressemble à un exemple (`change-me`, `dev-only`, `example`, `placeholder`,
`<…>`) arrête le boot. Générer avec `openssl rand -hex 48` : changer le secret
invalide **tous** les jetons, seule révocation globale disponible.

Un e-mail inconnu exécute une vérification factice : le temps de réponse et le
message ne distinguent pas « e-mail inconnu » de « mot de passe faux ».

## Session navigateur

Le JWT est stocké dans le cookie `btbf_session` : `httpOnly` (illisible en
JavaScript), `SameSite=Lax`, `Path=/`, `Secure` par défaut, `Max-Age` =
`expiresIn`. Seuls `NODE_ENV=development` et `BTBF_INSECURE_COOKIES=true`
désactivent `Secure`, pour les tests HTTP locaux. Le jeton n'est jamais renvoyé
dans la réponse JSON de login, ni journalisé.

La déconnexion vérifie `Origin` quand il est présent (`403 invalid_origin`).
Un JWT volé reste utilisable jusqu'à expiration : la déconnexion n'est pas une
révocation.

## Audit

Collection `audit_logs` : une ligne par appel authentifié (middleware) et par
événement `auth.login` / `auth.login_failed` / `auth.logout` (service).

Champs : `method`, `path` (sans query string), `statusCode`, `actorId`,
`actorEmail`, `role`, `ip`, `userAgent`, `durationMs`, `at`. Exclus :
`/health`, `/docs`, `/openapi.json`, `/redoc`, `/auth/login`, `/auth/logout`
(ces deux routes écrivent leur propre événement). Jamais stockés : mot de
passe, jeton, en-tête `Authorization`, corps de requête — le modèle
`AuditEntry` est fermé (`extra="forbid"`). Un échec d'insertion est journalisé
applicativement et **n'échoue jamais** la requête auditée. Index TTL
**90 jours**.

## Frontière de confiance (IP)

`resolve_client_ip` applique une règle unique : un pair direct **privé**
(RFC 1918, loopback, IPv6 local) est un proxy supposé, on retient le
**premier** saut de `X-Forwarded-For` s'il est une IP valide ; tout autre pair
donne l'adresse du pair, en-tête ignoré ; en-tête absent ou illisible, adresse
du pair.

L'API n'étant pas publiée, cette règle suppose que le proxy **écrase**
`X-Forwarded-For`. Caddy, par défaut, ajoute à la valeur du client :
configurer `header_up X-Forwarded-For {remote_host}` sur le `reverse_proxy` de
l'API, sinon un client choisit le premier saut. L'adresse du pair reste non
falsifiable.

## Données personnelles (RGPD)

Finalité : dossier de vérification sur un candidat, à partir de sources
ouvertes, dans un cadre de recrutement. Base légale à documenter avec le DPO
(intérêt légitime ou consentement). Minimisation : nom, fonction, e-mail,
pseudonyme, localisation, sources publiques, constats — aucune donnée sensible
ne doit être saisie. Aucune décision automatisée : le score est un hash de
démonstration et le dossier reste soumis à une revue humaine.

Rétention : `audit_logs` 90 jours (TTL) ; comptes de démonstration jusqu'à
suppression manuelle ; dossiers **non définis**, aucune purge automatique. Les
droits (accès, rectification, effacement, limitation, opposition) sont traités
**manuellement** : aucune route dédiée. Une AIPD est probablement requise
(article 35) avant toute donnée réelle. MongoDB est auto-hébergé ; GHCR ne
reçoit que du code et des images.

## Secrets

Uniquement par variables d'environnement ; `.env` est ignoré par Git, seul
`.env.example` est versionné, sans valeur réelle. Un secret poussé est
**compromis** : le révoquer, pas seulement le supprimer. Les logs ne
contiennent ni jeton ni donnée personnelle. Le token GHCR doit être limité à
`read:packages`. Ne jamais éditer l'environnement Compose chiffré de Dokploy.

## Limites connues

- Pas de liste de révocation ni de refresh token : seule la rotation du secret
  ou la désactivation du compte agit immédiatement.
- **Pas de limitation de débit** sur `/auth/login` : le bourrage
  d'identifiants reste possible.
- Rôles `analyst` / `admin` stockés mais **aucune route restreinte par rôle** ;
  aucune autorisation par ressource.
- Aucune route de création de compte, changement ou réinitialisation de mot de
  passe ; `ip` dépend de la configuration du proxy.

## Signaler une vulnérabilité

Jamais d'issue publique. Utiliser les GitHub Security Advisories du dépôt
concerné :

- <https://github.com/born2tofound/btbf-front/security/advisories/new>
- <https://github.com/born2tofound/btbf-api/security/advisories/new>
- <https://github.com/born2tofound/btbf-platform/security/advisories/new>

Inclure version/commit, environnement, étapes de reproduction, impact et
preuve. Accusé de réception sous 72 h ouvrées ; divulgation coordonnée après
correctif. Périmètre critique : fuite de secret, accès non autorisé à Mongo ou
à l'API, injection, exposition de données personnelles, contournement Pydantic
ou des server actions, dépendance vulnérable connue. Politique complète :
[`SECURITY.md`](https://github.com/born2tofound/.github/blob/main/SECURITY.md).
