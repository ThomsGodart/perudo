# Contrôles d'accès : perudo

> État au 2026-12-07. Source : `cloudflare/src/index.js`, `cloudflare/wrangler.jsonc`.

Il n'existe pas de RLS : pas de base de données. Les contrôles d'accès sont ceux du Worker.

| Contrôle | Règle dans le code | Effet |
|---|---|---|
| Chemin | `/room/<CODE>`, code de 4 lettres majuscules | Autre chemin : 404 |
| Protocole | En-tête `Upgrade: websocket` obligatoire | Sinon : 426 |
| Origine | Liste `ALLOWED_ORIGINS`, plus `localhost` et `127.0.0.1`, et les clients sans origine | Origine refusée : 403 |
| Identifiant | `id` de 1 à 64 caractères, `[\w-]` | Absent ou invalide : 400 |
| Capacité | 16 téléphones au plus | Salle pleine : 429 |
| Taille | 64 Kio par message | Message ignoré |
| Expéditeur | Pris de l'étiquette de connexion | Un message ne peut pas se faire passer pour un autre |

## Limites connues, à décider

1. **L'origine n'est pas une authentification.** Un client hors navigateur n'envoie pas d'origine et est accepté. Quiconque connaît le code de salle peut donc se connecter.
2. **L'identifiant de téléphone n'est pas authentifié.** Une connexion qui reprend un identifiant existant ferme l'ancienne (code 4000). Quelqu'un qui connaît le code de salle et un identifiant peut donc éjecter un joueur. Pour une partie entre amis, le risque est accepté ; pour davantage, il faudrait un jeton signé par l'hôte.
3. **Pas de journal.** Aucune trace des connexions ni des fermetures. Ajouter un journal si un incident doit être reconstitué.

Décision à noter : accepter les points 1 et 2 pour un usage entre amis, ou ajouter un jeton à la connexion.
