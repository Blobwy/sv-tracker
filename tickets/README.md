# Tickets

Un fichier Markdown par ticket. Le nom du fichier est `T-XXX-slug-court.md`.

## Frontmatter

```
---
id: T-001
title: Titre court à l'impératif
status: todo
milestone: 1
depends_on: []
created: 2026-12-04
closed:
---
```

`status` prend une seule de ces valeurs:

| Valeur | Sens |
|---|---|
| `todo` | pas commencé |
| `doing` | en cours, un seul ticket à la fois idéalement |
| `blocked` | bloqué, la raison est écrite dans le corps du ticket |
| `done` | terminé, `closed` est rempli |

## Corps du ticket

Trois sections, toujours les mêmes:

- **Contexte**: pourquoi ce ticket existe
- **Critères d'acceptation**: liste de cases à cocher, vérifiables. Si on ne peut pas cocher sans ambiguïté, le critère est mal écrit
- **Notes**: ce qui a été découvert en travaillant dessus. C'est ici que les échantillons de données, les erreurs rencontrées et les décisions mineures s'accumulent

## Règles

- Un agent IA peut créer un ticket, changer son `status` et le fermer. Il ne supprime jamais un fichier de ticket, Git garde l'historique de toute façon
- Fermer un ticket veut dire: tous les critères cochés, `status: done`, `closed` rempli, et une entrée dans `JOURNAL.md`
- Un ticket qui dépasse une session de travail est trop gros, le découper
- `milestone` vaut 1, 2 ou 3. C'est le grand découpage du projet, décrit dans `docs/ARCHITECTURE.md`
- Ne pas détailler un ticket qu'on ne touchera pas avant des semaines. Le garder en une ligne dans `BACKLOG.md` et l'étoffer au moment de le prendre
