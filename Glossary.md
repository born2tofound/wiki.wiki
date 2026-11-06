# Glossary

Vocabulaire du produit et de la stack. Une définition = un usage réel dans le
code ou la documentation, pas une définition générale.

## Produit

| Terme | Définition |
| --- | --- |
| **OSINT** | Renseignement à partir de sources ouvertes : web, presse, registres publics. Aucun accès privé, aucun contournement. |
| **CTI** | _Cyber Threat Intelligence_ : veille sur des indicateurs (domaine, empreinte SHA-256, IP) produisant des alertes reliées aux dossiers. |
| **Dossier / investigation** | Ensemble des sources, constats et événements réunis sur un sujet, identifié par `inv-XXX` et une référence `BTBF-YYYY-XXXX`. |
| **Sujet (_subject_)** | Personne concernée par le dossier : nom, fonction recherchée, e-mail, pseudonyme, localisation, alias. |
| **Famille de sources** | Catégorie fermée : `social`, `professional`, `web`, `press`, `registry`, `leak`. |
| **Source (_source hit_)** | Preuve collectée : domaine, titre, URL, extrait, confiance 0–100, date de collecte, statut vérifié. |
| **Constat (_finding_)** | Conclusion locale : gravité `low`/`medium`/`high`/`critical`, détail, sources liées, confirmé ou non. |
| **Chronologie (_timeline_)** | Événements datés d'un dossier, de type `collection`, `correlation`, `verification`, `alert`, `review`. |
| **Score de risque** | Entier 0–100 affiché par le `RiskMeter`. En démo, hash déterministe ; jamais une décision. |
| **Confiance** | Entier 0–100 porté par un dossier ou une source, distinct du risque. |
| **Revue humaine** | Étape obligatoire avant toute conclusion : aucune décision automatisée sur un candidat. |
| **Signal** | Le vermillon de la palette (`#C8241C` clair, `#E14A3F` sombre), réservé à la trace, au risque élevé et aux alertes critiques. |
| **Alerte** | Entrée CTI identifiée par `alert-XXX` / `CTI-YYYY-XXX`, avec gravité, indicateur et statut de triage. |
| **Triage** | État d'une alerte : `new`, `triaged`, `mitigated`. |
| **Démo** | Jeu fictif de 8 dossiers et 8 alertes, marqué `demo: true`, seedé uniquement si la base est vide. |

## API et sécurité

| Terme | Définition |
| --- | --- |
| **JWT** | Jeton signé autoporteur. Claims : `sub`, `email`, `role`, `iss`, `iat`, `exp`. |
| **HS256** | Algorithme de signature symétrique du JWT ; seul algorithme accepté. |
| **TTL** | Durée de vie. Jeton : 60 min par défaut. Audit : 90 jours via index TTL MongoDB. |
| **Argon2id** | Fonction de hachage des mots de passe (`pwdlib`), jamais réversible. |
| **Révocation** | Invalidation d'un jeton. Non implémentée : seule la rotation de `JWT_SECRET` ou la désactivation du compte agit. |
| **Enveloppe d'erreur** | Format stable `{"error": string, "message": string}`, sans stack trace. |
| **Seed** | Chargement opt-in du jeu fictif (`SEED_DEMO=true`), idempotent et non destructif. |
| **Audit** | Collection `audit_logs` : une ligne par appel authentifié, sans mot de passe, jeton ni en-tête `Authorization`. |
| **RBAC** | Autorisation par rôle. Les rôles `analyst`/`admin` existent mais ne restreignent aucune route aujourd'hui. |
| **RGPD** | Cadre des données personnelles : finalité, minimisation, rétention, droits. Voir [[Security]]. |
| **AIPD** | Analyse d'impact relative à la protection des données (article 35) ; probablement requise avant des données réelles. |

## Front

| Terme | Définition |
| --- | --- |
| **BFF** | _Backend For Frontend_ : le serveur Next relaie l'API, garde le jeton côté serveur et expose `/api/auth/*` et `/api/health`. |
| **Cookie httpOnly** | Cookie `btbf_session` inaccessible en JavaScript, `SameSite=Lax`, `Secure` par défaut. |
| **`live` / `mock`** | Modes de données du front. `live` est le défaut fail-safe ; `mock` doit être demandé explicitement. |
| **Locale** | `fr` ou `en`, préfixe obligatoire dans l'URL ; les contenus de données restent en français. |
| **beUI** | Bibliothèque de composants animés utilisée dans la console (palette ⌘K, table, onglets, toasts, bottom sheet…). |
| **`prefers-reduced-motion`** | Préférence système respectée : Lenis, ScrollTrigger, shader et interactions magnétiques désactivés. |

## Infrastructure

| Terme | Définition |
| --- | --- |
| **Dokploy** | Orchestrateur qui déploie `compose.yaml` (application `btbf-app-dajhjc`). |
| **GHCR** | GitHub Container Registry : images privées `btbf-front` et `btbf-api`, tirées avec un PAT `read:packages`. |
| **Submodule** | Pointeur vers un **commit** d'un autre dépôt ; `btbf-platform` épingle `btbf-front` et `btbf-api`. |
| **Compose** | Description des trois services, du volume et des healthchecks ; source de vérité du déploiement. |
| **Caddy** | Reverse proxy public : `btbf.cleeryy.cloud` → `obiwan:3005`. |
| **Healthcheck** | Sonde interne : `mongosh` pour Mongo, `/health` pour l'API, `/fr` pour le front. |
| **MongoDB** | Base `btbf`, volume `mongo-data`, port non publié en production. |
| **Pydantic** | Validation stricte des entrées/sorties (`extra="forbid"`, alias `camelCase`). |
