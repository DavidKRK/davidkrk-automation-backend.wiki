# Connecteurs de streaming

La Lambda `stream-orchestrator` s'exécute **toutes les 5 minutes** et fait avancer les sessions `StreamSession` vers les destinations `StreamDestination` (YouTube, Twitch, Facebook).

## Phases

- `pending` → `starting` : `prepareLive`
- `starting` → `live` : `startLive`
- `live` → `ending` : quand `plannedEndAt` est atteint
- `ending` → `ended` : `stopLive`

## Variables

| Variable | Obligatoire | Rôle |
|----------|-------------|------|
| `CONNECTOR_WEBHOOK_SECRET` | oui | Secret de signature des appels sortants |
| `YOUTUBE_LIVE_WEBHOOK_URL`, `TWITCH_LIVE_WEBHOOK_URL`, `FACEBOOK_LIVE_WEBHOOK_URL` | non | Endpoints des intégrations |
| `ALLOW_SIMULATED_CONNECTORS` | non | `true` pour simuler sans webhook, en sandbox/dev uniquement |

## Secret

- Générer avec `openssl rand -base64 32` (au moins 32 octets).
- Le configurer comme secret Amplify dans chaque environnement.

## Protection anti-rejeu

- `X-Signature` : HMAC SHA-256 du corps JSON (compatibilité historique).
- `X-Signature-Timestamped` : calculé sur `X-Timestamp + "." + corps JSON`.
- Le récepteur doit rejeter tout `X-Timestamp` hors de la fenêtre de fraîcheur, puis vérifier `X-Signature-Timestamped`.

## Production

Les URLs webhook doivent être en HTTPS et `ALLOW_SIMULATED_CONNECTORS` doit rester à `false`.
