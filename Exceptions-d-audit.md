# Exceptions d'audit

Les exceptions temporaires à `npm audit` sont listées dans `.github/security/audit-exceptions.json`. Elles ne concernent que des vulnérabilités amont sans correctif disponible.

## Règles

- Le **Security Audit Gate** bloque toute vulnérabilité directe high/critical qui n'a pas d'exception exacte (mêmes identifiants d'advisories et même sévérité).
- Chaque exception a un propriétaire, une issue de suivi, une date d'expiration et un plan de retrait.
- Passé la date `expiresOn`, le gate échoue jusqu'au retrait ou à la prolongation de l'exception.
- Un avertissement est émis 60 jours avant l'échéance.

## Échéances actuelles

Les 8 exceptions Amplify expirent le **15 février 2027**. Le suivi se fait dans l'issue [#171](https://github.com/DavidKRK/davidkrk-automation-backend/issues/171) et le rappel de revue dans l'issue [#245](https://github.com/DavidKRK/davidkrk-automation-backend/issues/245).

## Procédure de réévaluation

1. Vérifier si une version amont corrige l'advisory (`npm view <paquet> version`, puis `npm audit`).
2. Si la vulnérabilité a disparu : retirer l'exception et l'ignore Dependabot associé.
3. Sinon : documenter les preuves dans l'issue #171 et proposer une nouvelle échéance, approuvée par une seconde personne.
4. Toute mise à niveau doit passer `npm ci`, `npm audit`, le typecheck et les tests.

Le suivi hebdomadaire (`security-upstream-monitor.mjs`) publie son état sur l'issue #171 quand une nouvelle version est disponible ou qu'une échéance approche.
