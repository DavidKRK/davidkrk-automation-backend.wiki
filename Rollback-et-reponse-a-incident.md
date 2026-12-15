# Rollback et réponse à incident

## En cas d'échec de déploiement ou de régression

1. Suspendre les opérations automatisées concernées et limiter le trafic, ou désactiver l'intégration touchée.
2. Dans Amplify Console, redéployer le dernier build connu comme sain, sur la même branche et le même environnement. Ne jamais basculer vers une application ou une branche d'un autre environnement.
3. Vérifier les logs Lambda et AppSync, les alarmes, les appels webhook et les écritures DynamoDB.
4. Confirmer le retour à la normale.

## Incident impliquant un secret

- Révoquer le secret, en générer un nouveau dans le même environnement.
- Mettre à jour la configuration sans publier la valeur.
- Vérifier les journaux pour repérer des usages anormaux.

## Modification de schéma ou de clé DynamoDB

- Arrêter le déploiement.
- Restaurer depuis le point de sauvegarde DynamoDB vérifié, selon la procédure de l'opérateur AWS.
- Ne pas tenter de restauration destructive ni rejouer des écritures sans validation.

## Après l'incident

Consigner la chronologie, l'impact, les actions et le suivi dans un ticket d'incident.
