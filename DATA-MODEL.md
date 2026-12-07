# Modèle de données : perudo

> État au 2026-12-07. Source : `cloudflare/src/index.js`. Il n'y a pas d'entité persistante.

## Entités en mémoire (par salle)

### Salle (`Room`, un objet par code de salle)

- Un ensemble de connexions WebSocket, **au plus 16** (`MAX_PHONES`).
- Une connexion par identifiant de téléphone : la connexion qui revient remplace la précédente (fermeture avec le code 4000, « replaced »).
- Les connexions sont en hibernation quand personne ne parle : la salle ne coûte rien en attente.

### Connexion (WebSocket)

| Élément | Source |
|---|---|
| Étiquette (*tag*) | Identifiant du téléphone, fixé à l'ouverture |
| Expéditeur | Lu depuis l'étiquette, **jamais** depuis le message |

### Message entrant

```json
{ "to": "identifiant-optionnel", "body": { ... } }
```

| Règle | Valeur |
|---|---|
| Type | Chaîne de caractères (les messages binaires sont ignorés) |
| Taille maximale | 64 Kio |
| `body` | Objet obligatoire |
| `to` | Chaîne optionnelle ; sans `to`, le message va à toutes les connexions de la salle sauf l'émetteur |

### Message relayé

```json
{ "from": "identifiant-de-l-emetteur", "body": { ... } }
```

## Relations

```
Salle 1 ──── n Connexion   (étiquette = identifiant de téléphone)
Message entrant  ──relayé vers──>  Connexions de la salle
```

Aucune relation n'est stockée : tout disparaît à la fermeture de la dernière connexion.
