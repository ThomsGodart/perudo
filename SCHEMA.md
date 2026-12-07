# Schéma : perudo

> État au 2026-12-07, d'après `cloudflare/wrangler.jsonc` et `cloudflare/src/index.js`.

## Pas de base de données

Perudo ne stocke rien côté serveur. Le serveur Cloudflare relaie les messages entre téléphones d'une même salle ; **le téléphone de l'hôte fait tourner la partie**.

| Où | Technologie | Contenu | Persistant |
|---|---|---|---|
| Worker `perudo-rooms` | Durable Object `Room` | Connexions WebSocket d'une salle, en mémoire | Non |
| Application (Flutter) | Aucun stockage serveur | État de la partie, sur l'hôte | Selon l'application |

## Durable Object `Room`

| Élément | Valeur |
|---|---|
| Binding | `ROOMS` |
| Classe | `Room` (sauvegarde SQLite, imposée par le plan gratuit) |
| Identifiant | dérivé du code de salle (`idFromName`) |
| Variable | `ALLOWED_ORIGINS` : `https://thomsgodart.github.io` |

Le moteur SQLite de la classe est déclaré, mais **le code n'écrit rien dans `this.ctx.storage`**. Ajouter une écriture serait un changement de schéma : voir [MIGRATIONS.md](MIGRATIONS.md).

## Formats qui circulent

| Élément | Format |
|---|---|
| Code de salle | 4 lettres majuscules (`/^[A-Z]{4}$/`) |
| Identifiant de téléphone | 1 à 64 caractères : lettres, chiffres, `_`, `-` |
| Message | JSON `{ "to"?: string, "body": object }`, 64 Kio maximum |
| Message relayé | JSON `{ "from": string, "body": object }` |

Détail : [DATA-MODEL.md](DATA-MODEL.md).
