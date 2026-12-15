# Workflows CI/CD

Les workflows se trouvent dans `.github/workflows/`. Les horaires sont en UTC.

| Workflow | Déclenchement | Rôle |
|----------|---------------|------|
| **Security Audit Gate** (`security-audit-gate.yml`) | push, pull request, lundi 03:30 | Bloque les vulnérabilités directes high/critical non couvertes par une exception. Lance aussi le suivi hebdomadaire des exceptions. Check requis pour fusionner dans `main`. |
| **OSV-Scanner** (`osv-scanner.yml`) | pull request, push, lundi 04:15 | Analyse `package-lock.json` et publie dans Code scanning. Ne bloque pas la fusion. |
| **Analyse Nocturne** (`nightly-analysis.yml`) | dimanche 02:00, manuel | Produit le rapport d'analyse (typecheck, npm audit, dépendances obsolètes) dans une issue. |
| **Audit LLM** (`nightly-llm-audit.yml`) | dimanche 02:15, manuel | Audit assisté par modèle de langage. |
| **Nightly AutoFix** (`nightly-autofix-from-report.yml`) | dimanche 02:45, manuel | Propose des correctifs de sécurité puis de dépendances, dans une PR à relire. |
| **Release** (`release.yml`) | tag `v*` | Crée la release GitHub. Voir [Releases](Releases). |

## Bonnes pratiques

- Ne pas désactiver le Security Audit Gate : il protège `main`.
- Une PR générée par le Nightly AutoFix doit être relue avant fusion.
- Consulter le dernier run d'un workflow avec `gh run list --workflow <nom>` avant d'intervenir.
