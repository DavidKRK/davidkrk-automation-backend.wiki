# Contribuer

Le guide général est dans [CONTRIBUTING.md](https://github.com/DavidKRK/davidkrk-automation-backend/blob/main/CONTRIBUTING.md). Cette page décrit le flux pratique du dépôt.

## Flux

1. Partir de `main` à jour : `git switch main && git pull`.
2. Créer une branche avec un préfixe clair : `feat/`, `fix/`, `ci/`, `docs/`, `chore/`.
3. Commiter avec des messages au format `type(scope): description` (par exemple `ci: ...`, `docs: ...`).
4. Pousser la branche et ouvrir une pull request vers `main`.
5. Attendre les checks requis, résoudre les commentaires de revue, puis fusionner en **squash**.

## Protection de `main`

- Aucun push direct : tout passe par une pull request.
- Le check **Audit gate (direct high/critical)** est requis.
- Une revue humaine est demandée pour les PR automatiques.

## Pièges connus

- Une PR en retard sur `main` peut perdre le check requis : utiliser `gh pr update-branch <numéro>` puis relancer les checks.
- Ne jamais committer de secrets ni de fichiers de rapport (`audit*.json`).
