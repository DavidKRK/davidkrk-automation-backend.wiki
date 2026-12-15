# Déploiement Amplify

Le déploiement est piloté par Amplify Hosting à partir de `amplify.yml`.

## Pipeline

- **preBuild** : installation de `libatomic`, passage sur Node 26 (`nvm install 26`), puis `npm ci`.
- **build** : `npx ampx pipeline-deploy --branch $AWS_BRANCH --app-id $AWS_APP_ID`.
- **frontend** : aucun site ; un `dist/index.html` vide est généré.

## Variables et secrets

- Les variables d'environnement se configurent dans **Amplify Console → App settings → Environment variables**.
- Les secrets des Lambdas (`YOUTUBE_API_KEY`, `YOUTUBE_CHANNEL_ID`, `CONNECTOR_WEBHOOK_SECRET`) se configurent avec `npx ampx secret set <NOM>`. Les variables classiques d'Amplify Console ne leur sont pas transmises.
- Ne jamais afficher les valeurs de secrets dans les journaux.

## Contrôles avant mise en production

Voir la section « Contrôles opérationnels avant mise en production » du [README](https://github.com/DavidKRK/davidkrk-automation-backend#variables-denvironnement-requises). En production, `ALLOW_SIMULATED_CONNECTORS` doit rester à `false`.
