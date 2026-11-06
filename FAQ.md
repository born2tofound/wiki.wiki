# FAQ

## Les données affichées sont-elles réelles ?

Non. Le jeu livré contient 8 dossiers et 8 alertes entièrement fictifs :
identités inventées, URLs `example.com`, adresses IP des plages de
documentation (RFC 5737). Chaque dossier porte `demo: true`. L'API ne collecte
rien en direct et n'appelle aucun fournisseur de données.

## Quelle différence entre `live` et `mock` ?

- `live` (défaut) : le front appelle l'API `${BTBF_API_URL}`, la session est
  obligatoire, les données viennent de MongoDB.
- `mock` : store en mémoire du serveur Next, seedé depuis les fixtures, latence
  simulée, aucune authentification, aucun audit persistant.

Seule la valeur explicite `BTBF_DATA_MODE=mock` active les fixtures ; toute
autre valeur vaut `live`. Voir [[Frontend]].

## Pourquoi des données fictives ?

Le projet est pédagogique (ESGI 2026) et ne vise pas le traitement de données
personnelles réelles. La démonstration doit rester honnête : pas de personne
réelle, pas d'entreprise réelle, pas de fuite réelle. Voir [[Security]] pour le
cadre RGPD.

## Comment réinitialiser la démo ?

Le seed ne s'exécute que si les collections sont **vides** :

1. supprimer les documents de `investigations` et `alerts` (ou la base `btbf`) ;
2. redémarrer l'API avec `SEED_DEMO=true`.

En local uniquement, `docker compose down -v` supprime aussi le volume
`mongo-data` — opération destructive, à ne jamais faire en production sans
sauvegarde.

## Comment changer le mot de passe des comptes de démo ?

Un compte existant n'est **jamais** réécrit, même si `DEMO_PASSWORD` change.
Pour repartir : supprimer les documents de `users`, définir le nouveau
`DEMO_PASSWORD`, redémarrer l'API. Il n'existe pas de route de changement de
mot de passe.

## Ma session expire au bout d'une heure, pourquoi ?

Le jeton est un porteur : `ACCESS_TOKEN_TTL_MINUTES` vaut 60 par défaut, pour
limiter la fenêtre d'un cookie volé. Il n'y a ni refresh token ni révocation ;
il suffit de se reconnecter. Le déploiement Compose peut fixer une autre valeur
(voir la divergence signalée dans [[Deployment]]).

## Où vivent les secrets ?

Uniquement dans l'environnement : `.env` local ignoré par Git, variables
Dokploy en production. `.env.example` ne contient aucune valeur réelle ;
`JWT_SECRET` y est vide exprès pour qu'une recopie échoue au démarrage. Voir
[[Security]].

## Pourquoi deux images Docker au lieu d'une ?

Node 22 et Python 3.13 ont des runtimes, utilisateurs et cycles de vie
différents. Deux images ont des caches de build indépendants, leur propre
`HEALTHCHECK` et leur propre release. Mongo est un troisième service, avec son
volume. Voir [[Architecture]].

## Pourquoi la console est-elle protégée et pas la vitrine ?

La vitrine est publique par nature. La console expose des dossiers, des
sources et des alertes : elle exige une session (`requireSession`, cookie
`btbf_session`, validation `/auth/me` à chaque requête). En mode `mock`, la
garde est désactivée volontairement pour que la démo reste utilisable sans API.

## Que se passe-t-il si MongoDB tombe ?

L'API répond `503` sur `/health` et ne démarre pas si Mongo est injoignable au
boot. En production, le front attend `api` healthy, qui attend `mongo` healthy :
un échec Mongo empêche le front de démarrer. C'est volontaire — pas de faux
positif. Voir [[Operations]].

## Y a-t-il un score ou une décision automatisée ?

Il y a un score de risque 0–100 et un niveau de confiance, mais aucune décision
automatisée : le dossier reste soumis à une revue humaine. En démonstration, le
score est un hash déterministe, pas une prédiction. Le scoring automatisé est
hors périmètre ([[Roadmap]]).

## Comment ajouter une page à ce wiki ?

Créer la page depuis l'onglet Wiki, nommer le fichier en anglais avec des
tirets, puis l'ajouter à `_Sidebar.md`. Les règles complètes sont dans
[[Wiki-Contributing]].
