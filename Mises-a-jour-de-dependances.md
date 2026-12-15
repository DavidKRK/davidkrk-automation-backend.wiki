# Mises à jour de dépendances

Trois sources de mises à jour coexistent : Dependabot, le rapport nocturne et le Nightly AutoFix.

## Sources

- **Dependabot** : PR automatiques pour chaque mise à jour, à relire et fusionner.
- **Rapport nocturne** (issue générée chaque dimanche) : liste les paquets obsolètes et les vulnérabilités.
- **Nightly AutoFix** : tente d'abord les correctifs de sécurité qui ne montent pas de version majeure, puis les mises à jour ciblées de dépendances (patch et minor).

## Règles

- Le Nightly AutoFix ne monte jamais TypeScript ni `@types/node` en majeure (garde-fou dans le workflow). Les autres migrations majeures, comme TypeScript 7, se font à la main, dans une PR dédiée.
- Le Nightly AutoFix ne committe que `package-lock.json` pour les correctifs de sécurité.
- Après toute mise à jour : `npm ci`, `npm audit`, `npm run typecheck`, `npm test`.
- Une vulnérabilité sans correctif amont passe par une exception : voir [Exceptions d'audit](Exceptions-d-audit).

## Vérifier l'état

```bash
gh pr list --author "app/dependabot"
gh run list --workflow nightly-autofix-from-report.yml --limit 3
```
