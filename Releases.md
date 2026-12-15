# Releases

Les versions suivent le [versionnage sémantique](https://semver.org/lang/fr/) et sont publiées par un tag `v*`.

## Procédure

```bash
git switch main && git pull
git tag vX.Y.Z
git push origin vX.Y.Z
```

Le workflow `.github/workflows/release.yml` crée la release GitHub avec les notes générées depuis les pull requests. Il ne recrée pas une release existante.

## Points de vigilance

- Ne réutilisez jamais un numéro de version déjà publié : créez une nouvelle version.
- Le tag est créé depuis `main` à jour, comme indiqué ci-dessus.
- Le [CHANGELOG.md](https://github.com/DavidKRK/davidkrk-automation-backend/blob/main/CHANGELOG.md) résume les versions ; le détail reste dans les [releases GitHub](https://github.com/DavidKRK/davidkrk-automation-backend/releases).
