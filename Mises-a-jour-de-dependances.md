# Mises à jour de dépendances

Trois sources de mises à jour coexistent : Dependabot, le rapport nocturne et le Nightly AutoFix.

## Sources

- **Dependabot** : PR automatiques pour chaque mise à jour, à relire et fusionner.
- **Rapport nocturne** (issue générée chaque dimanche) : liste les paquets obsolètes et les vulnérabilités.
- **Nightly AutoFix** : tente d'abord les correctifs de sécurité, puis les mises à jour autorisées (patch et minor). Les majeures ne sont pas automatisées.

## Règles

- Les migrations majeures (par exemple TypeScript 7) se font à la main, dans une PR dédiée.
- Le Nightly AutoFix ne committe que `package-lock.json` pour les correctifs de sécurité.
- Après toute mise à jour : `npm ci`, `npm audit`, `npm run typecheck`, `npm test`.
- Une vulnérabilité sans correctif amont passe par une exception : voir [Exceptions d'audit](Exceptions-d-audit).

## Vérifier l'état

```bash
gh pr list --author "app/dependabot"
gh run list --workflow nightly-autofix-from-report.yml --limit 3
```
