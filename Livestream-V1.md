# Lancement d'un livestream (V1)

1. Créer ou activer les `StreamDestination` (YouTube, Twitch, Facebook).
2. Créer une `StreamSession` avec `status = pending` et les destinations visées dans `destinationsJson`.
3. Démarrer le stream dans OBS (profil et scène).
4. `stream-orchestrator` enchaîne automatiquement : pré-live, live, puis post-live à `plannedEndAt`.
5. `post-live-maintenance` archive la session terminée dans `ContentPost`.

Le détail du cycle de vie et des connecteurs est dans [Connecteurs de streaming](Connecteurs-de-streaming).
