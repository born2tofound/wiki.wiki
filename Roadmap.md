# Roadmap

État daté du 2026-11-06. Une route ne passe à « disponible » que lorsqu'elle est
mergée, testée et documentée. Sources :
[`docs/ROADMAP.md`](https://github.com/born2tofound/btbf-api/blob/main/docs/ROADMAP.md)
et [`docs/AUTH.md`](https://github.com/born2tofound/btbf-api/blob/main/docs/AUTH.md).

## Livré

| Brique | Version | Détail |
| --- | --- | --- |
| API métier | api `0.3.0` | investigations, alertes, statistiques, seed fictif |
| Authentification | api `0.3.0` | login / me / logout, JWT HS256, Argon2id |
| Audit | api `0.3.0` | une ligne par appel authentifié, TTL 90 jours |
| CTI | api `0.3.0` | scheduler mono-processus, catalogue de 6 indicateurs |
| Console | front `0.4.0` | session, login, dossier, alertes, composants beUI |
| Vitrine | front `0.4.0` | FR/EN, dark par défaut, mouvement réduit respecté |
| Déploiement | platform `0.4.0` | Compose prod/dev, GHCR, Dokploy, Caddy |

## Prochain

| Chantier | Pourquoi | Où |
| --- | --- | --- |
| **Rate limiting** | aucune protection contre le bourrage d'identifiants sur `/auth/login` | API ou reverse proxy, par identité et par IP |
| **RBAC** | `analyst` / `admin` sont stockés mais aucune route n'est restreinte | décider les routes par rôle |
| **Refresh / révocation** | jeton porteur sans liste de révocation ; la déconnexion n'invalide rien | refresh token ou liste, avec purge |
| **Pagination** | les listes renvoient toutes les lignes | contrat curseur partagé front/API |
| **Rétention et suppression** | aucune purge des dossiers, aucune route d'export | politique par espace, export avant suppression |
| **Password lifecycle** | création, changement et reset sont manuels | flux authentifié + limitation de débit |
| **Observabilité** | logs non structurés, pas de request id | logs structurés, readiness vs liveness, métriques |
| **Background worker** | le scheduler CTI vit dans le processus API | worker dédié ou file de messages |
| **Collecte réelle** | l'API stocke et sert, elle ne collecte pas | pipeline séparé, avec revue juridique et éthique propre |

## Déclaré, non implémenté

| Route | Intention |
| --- | --- |
| `PATCH /investigations/{id}` | mise à jour du statut et de l'assignation |
| `GET /investigations/{id}/sources` | sources collectées avec dates et statut |

Question ouverte sur les identifiants : `inv-XXX` + `BTBF-YYYY-XXXX` convient à
la démo ; un déploiement réel préférerait probablement un UUIDv7 comme clé de
stockage, la référence restant un libellé d'affichage.

## Hors périmètre (pour l'instant)

- **Scraping ou appels à des fournisseurs de données depuis l'API** : la
  collecte est un sujet séparé, avec sa propre revue juridique et éthique.
- **Scoring ou conclusion automatisée** : le produit produit un dossier et une
  revue humaine. Les scores générés sont des hashs de démonstration, pas des
  prédictions.
- Toute donnée personnelle réelle : la démo reste fictive.

## Comment un item avance

1. Issue décrivant le besoin et le contrat.
2. Branche `<type>/<ticket>-<slug>`, PR sous ~400 lignes utiles.
3. Modèle + service + repository + tests dans la même PR ; pas de route sans
   test sur son chemin critique.
4. Tableau des routes du `README` mis à jour, `.env.example` si un réglage est
   ajouté, entrée `CHANGELOG.md`.

Voir [[Contributing]] pour le flux complet et [[API]] pour le contrat actuel.
