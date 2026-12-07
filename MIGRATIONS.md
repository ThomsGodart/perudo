# Migrations : perudo

> État au 2026-12-07. Source : `cloudflare/wrangler.jsonc`.

Il n'existe pas de migration de base de données. Les seules « migrations » sont celles des **classes Durable Object**, déclarées dans `wrangler.jsonc` :

| Tag | Changement |
|---|---|
| `v1` | `new_sqlite_classes: ["Room"]` : crée la classe `Room` avec stockage SQLite |

## Règles

- Un tag déjà publié ne se modifie jamais : Cloudflare l'a appliqué une fois. Pour un changement, ajouter un tag `v2`.
- Renommer une classe déjà déployée oblige à une migration `renamed_classes` ; supprimer une classe avec ses données est une migration `deleted_classes`, à ne jamais lancer sans décision explicite.
- Si la salle commence à écrire dans `this.ctx.storage`, les données seront perdues à la fin d'une salle si le code ne les lit pas à la reprise : prévoir la relecture à l'ouverture.
