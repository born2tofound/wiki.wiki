# Frontend

Front Next.js 16 (App Router, React 19) : une vitrine publique et une console
d'investigation protégée, servies par la même image. `DESIGN.md` est la source
de vérité visuelle ; `SYSTEM.md` documente les primitives.

## Routes

| Route | Contenu |
| --- | --- |
| `/` | redirection vers `/{locale}` |
| `/[lang]` | vitrine (`fr` par défaut, `en`) |
| `/[lang]/login` | connexion (cookie de session) |
| `/[lang]/app` | tableau de bord de la console |
| `/[lang]/app/investigations` | liste, recherche, filtre de statut |
| `/[lang]/app/investigations/[id]` | dossier de vérification |
| `/[lang]/app/alerts` | flux Threat Intelligence |
| `/api/auth/login` | connexion, pose le cookie `btbf_session` |
| `/api/auth/logout` | déconnexion, efface le cookie |
| `/api/health` | sonde same-origin, relais serveur vers l'API |

`src/proxy.ts` choisit la locale (cookie `btbf-locale`, puis
`Accept-Language`, puis `fr`), conserve la route lors d'une bascule de langue
et pose `x-btbf-locale` / `x-btbf-pathname` sur la requête interne.

## Modes de données

| Mode | Déclenchement | Comportement |
| --- | --- | --- |
| `live` | **défaut** ; toute valeur autre que `mock` | `fetch` vers `${BTBF_API_URL}` ; session obligatoire ; erreurs typées `BtbfApiError` |
| `mock` | uniquement `BTBF_DATA_MODE=mock` (insensible à la casse) | store singleton serveur seedé depuis `src/lib/data/fixtures.ts`, latence simulée 250–550 ms, aucune authentification |

Le défaut est **fail-safe** : une variable absente ou mal orthographiée vaut
`live`, pour qu'une faute de configuration ne désactive jamais les gardes
d'authentification. En `mock`, les mutations persistent pendant la vie du
processus, ce qui rend les server actions testables, mais il n'y a **aucun
audit persistant**.

## Session et BFF

- Le JWT vit uniquement dans le cookie `btbf_session` : `httpOnly`,
  `SameSite=Lax`, `Path=/`, `Secure` par défaut, `Max-Age` = `expiresIn`
  renvoyé par l'API (repli 3600 s).
- `POST /api/auth/login` relaie `POST {BTBF_API_URL}/auth/login` et ne renvoie
  que `{ user }`. Codes stables : `400 invalid_body`, `401
  invalid_credentials`, `502 api_unreachable`, `502 upstream_error`, `502
  invalid_response`.
- `GET /auth/me` valide le jeton à chaque requête (`src/lib/auth/session.ts`,
  timeout 5 s, `cache: no-store`). Toute erreur équivaut à « pas de session ».
- Le proxy ne vérifie que la **présence** du cookie pour `/{fr,en}/app/**` ; le
  layout refait la validation complète. Un cookie mort est signalé par
  `expired=1` pour éviter la boucle `/app` ⇄ `/login`.
- `POST /api/auth/logout` vérifie `Origin` s'il est présent (`403
  invalid_origin`), efface le cookie, mais ne révoque pas le jeton côté API.
  `Secure` n'est désactivé que par `NODE_ENV=development` ou
  `BTBF_INSECURE_COOKIES=true`, pour les tests HTTP locaux.

## Variables d'environnement

Variables de **runtime** : la même image se déploie partout sans rebuild.

| Variable | Défaut | Rôle |
| --- | --- | --- |
| `BTBF_API_URL` | `http://127.0.0.1:8000` | base de l'API, vue **depuis le serveur Next** (`http://api:80` en Compose) |
| `BTBF_DATA_MODE` | `live` | `live` ou `mock` (seul `mock` explicite active les fixtures) |
| `SITE_URL` | `http://localhost:3000` | URL publique (metadata, Open Graph) |
| `BTBF_INSECURE_COOKIES` | absente | `true` force `Secure=false`, tests locaux uniquement |

## Design system

Concept : **le dossier de terrain** — papier froid, encre, filets 1 px,
références mono, tampons ; pas de dashboard SaaS.

| Élément | Valeur |
| --- | --- |
| Tokens clair | `paper #F3F2ED`, `ink #14181B`, `line #CFD0C7`, `signal #C8241C`, `verified #17547A`, `amber #A66A12`, `moss #3F5B45` |
| Tokens sombre (défaut) | `paper #0C120F`, `ink #E8EAE3`, `signal #E14A3F`, `verified #7FB3D1` |
| Typographie | Bricolage Grotesque (display), Instrument Sans (UI), IBM Plex Mono (données) |
| Géométrie | rayon `2px` maximum, filets `1px`, aucune ombre, aucun dégradé, aucun glass |
| Accent | vermillon rare : trace, risque élevé, alerte critique, un seul CTA fort par écran |

Primitives dans `src/components/system/` : `Panel`, `Ledger`/`LedgerRow`,
`Stamp`, `CornerTicks`, `RiskMeter`, `StatusBadge`, `SeverityBadge`,
`MetaLabel`, `TraceLine`, `SectionHeading`, `PageHeader`, `ActionLink`. Règle
structurante : un bloc est un filet, un panneau ou un registre — jamais une
carte arrondie.

La vitrine ajoute des composants landing-only (`TraceField` WebGL,
`SourceSpine`, `SectionRail`, `Magnetic`, `CursorReticle`, `SpecimenTilt`) que
la console ne monte jamais.

## Console

Composants beUI locaux dans `src/components/motion/` : `command-palette`
(⌘K), `select`, `table`, `tabs`, `expandable-tabs`, `bottom-sheet`,
`animated-toast-stack`, `number-ticker`, `animated-badge`, `bouncy-accordion`,
`morphing-search` ; graphiques dans `src/components/charts/`.

## i18n

- Locales `fr` et `en`, préfixe obligatoire dans l'URL.
- Dictionnaires typés dans `src/lib/i18n/dictionaries/` ; aucun libellé
  d'interface codé en dur.
- Les **contenus de données** (noms de sources, constats, résumés) restent en
  français : ce sont des données de démonstration, pas du chrome.
- `localePath()` conserve la locale sur les liens internes ; `html lang` suit
  la locale.

## Mouvement et accessibilité

- Vitrine : GSAP + ScrollTrigger, **un seul** moteur de smooth scroll (Lenis) ;
  la console garde le scroll natif.
- `prefers-reduced-motion` : Lenis et ScrollTrigger désactivés, shader figé sur
  une frame, tracés déjà dessinés, interactions magnétiques coupées.
- Contraste AA minimum, focus 2 px `verified` avec offset 2 px, cibles ≥ 44 px,
  navigation clavier complète, aucune information portée par la couleur seule,
  tableaux avec en-têtes, squelettes de chargement discrets.

Détails : [`DESIGN.md`](https://github.com/born2tofound/btbf-front/blob/main/DESIGN.md),
[`SYSTEM.md`](https://github.com/born2tofound/btbf-front/blob/main/SYSTEM.md).
