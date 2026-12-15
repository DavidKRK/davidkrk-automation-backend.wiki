# Incidents fréquents

- **Aucune destination active** : la session passe en `failed` avec `lastError`.
- **Plateforme non supportée** : la destination est rejetée par l'orchestrateur.
- **Webhook indisponible** : la phase concernée échoue et la session passe en `failed`.
- **Archive déjà créée** : ignorée automatiquement (idempotence DynamoDB).
- **Security Audit Gate en échec à l'expiration** : une exception d'audit a dépassé `expiresOn`. Voir [Exceptions d'audit](Exceptions-d-audit).
- **Release non créée après un tag** : vérifier le run `release.yml` avec `gh run view <id> --log-failed`.

> Ne jamais committer de valeurs de secrets dans le code source.
