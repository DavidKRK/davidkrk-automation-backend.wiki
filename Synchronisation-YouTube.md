# Synchronisation YouTube

La fonction `sync-youtube` copie les vidéos de la chaîne DavidKRK dans la table `ContentPost`. Elle s'exécute **toutes les heures** (planification dans `amplify/functions/sync-youtube/resource.ts`).

## Fonctionnement

- Les Shorts sont détectés et enregistrés avec l'URL `youtube.com/shorts/{id}`.
- Les écritures passent par IAM ; la lecture publique se fait via API Key.

## Secrets requis

| Secret | Rôle |
|--------|------|
| `YOUTUBE_API_KEY` | Clé Google Cloud avec YouTube Data API v3 activée |
| `YOUTUBE_CHANNEL_ID` | ID de la chaîne (commence par `UC`) |

Définir ces valeurs avec `npx ampx secret set`, après déploiement. Restreindre la clé à l'API YouTube Data API v3.

## Quota

| Appel | Coût |
|-------|------|
| `channels.list` | 1 unité |
| `playlistItems.list` | 1 unité |

Surveiller le quota dans la Google Cloud Console si la fréquence change.

Détail complet : [README de la fonction](https://github.com/DavidKRK/davidkrk-automation-backend/tree/main/amplify/functions/sync-youtube).
