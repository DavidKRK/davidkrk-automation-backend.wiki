# Contribuer

Le guide général est dans [CONTRIBUTING.md](https://github.com/DavidKRK/davidkrk-automation-backend/blob/main/CONTRIBUTING.md). Cette page décrit le flux pratique du dépôt.

## Flux

1. Partir de `main` à jour : `git switch main && git pull`.
2. Créer une branche au nom descriptif. Les branches récentes utilisent `ci/`, `docs/`, `fix/` ou `chore/` ; c'est une pratique observée, non une règle écrite.
3. Commiter avec des messages clairs. L'historique récent suit le format `type(scope): description`, sans règle écrite dans CONTRIBUTING.md.
4. Pousser la branche et ouvrir une pull request vers `main`.
5. Attendre les checks requis, résoudre les commentaires de revue, puis fusionner. Les fusions récentes sont faites en squash.

## Protection de `main`

- Aucun push direct : tout passe par une pull request.
- Le check **Audit gate (direct high/critical)** est requis.
- Une revue humaine est demandée pour les PR automatiques.

## Pièges connus

- Une PR en retard sur `main` peut perdre le check requis : utiliser `gh pr update-branch <numéro>` puis relancer les checks.
- Ne jamais committer de secrets ni de fichiers de rapport (`audit*.json`).
