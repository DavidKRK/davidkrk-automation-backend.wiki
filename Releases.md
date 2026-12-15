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

- Pousser un tag existant ne relance pas le workflow : utilisez un nouveau numéro de version.
- Le tag doit pointer sur un commit déjà fusionné dans `main`.
- Le [CHANGELOG.md](https://github.com/DavidKRK/davidkrk-automation-backend/blob/main/CHANGELOG.md) résume les versions ; le détail reste dans les [releases GitHub](https://github.com/DavidKRK/davidkrk-automation-backend/releases).
