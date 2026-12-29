# Fixtures

## `card_list_sample.json`

Réponse brute de l'API de cartes du portail officiel, réduite à trois cartes. Elle sert à écrire et tester la normalisation (T-004) sans appeler l'API.

**Provenance**: première page (`offset=0`), téléchargée le 2026-12-17 avec curl:

```
curl -H "Referer: https://shadowverse-wb.com/en/deck/cardslist/" -H "Lang: en" \
  "https://shadowverse-wb.com/web/CardList/cardList?offset=0"
```

**Antérieur au Set 11**: l'échantillon date d'avant la sortie de « Winterfest Wonders » (2026-12-23, `card_set_id` 10011). Son `count` de 887 est donc périmé et son `card_set_names` s'arrête à 10010.

**Les trois cartes**, choisies parce qu'elles se renvoient l'une à l'autre:

| card_id | Nom | Cas couvert |
|---|---|---|
| 10112120 | Good Fairy of the Pond | follower (`type` 1) avec un bloc `evo` objet |
| 10111310 | Fairy Convocation | sort (`type` 4), `atk`/`life` à 0, `evo` liste vide |
| 90011110 | Fairy | token (`is_token: true`), lui aussi un follower avec `evo` |

**Ce qui a été réduit**: `card_details`, `cards`, `specific_effect_card_info` et `sort_card_id_list` ne gardent que ces trois cartes. Tout le reste est intact, valeurs comprises:

- `count` vaut toujours 887, le vrai total de l'API au moment du téléchargement, pas 3
- `tribe_names`, `card_set_names`, `skill_names`, `skill_replace_text_names` et `stats_list` sont complets
- comme dans la vraie réponse, le token Fairy est dans `card_details` mais pas dans `sort_card_id_list`: il y figure parce que les deux autres cartes le citent dans `related_card_ids`

Seule la mise en forme change: indentation de 2 espaces, caractères non ASCII écrits tels quels.

## Refaire un échantillon

1. Télécharger une page avec la commande curl ci-dessus, dans un fichier hors du dépôt
2. Choisir les `card_id` à garder dans `data.card_details`
3. Réduire avec ce script, en lui passant le fichier téléchargé, le fichier de sortie et les `card_id`:

```python
import json
import sys

src, dst, *keep = sys.argv[1:]
raw = json.load(open(src, encoding="utf-8"))
reduced = {}
for key, value in raw["data"].items():
    if key in ("card_details", "cards", "specific_effect_card_info"):
        reduced[key] = {k: v for k, v in value.items() if k in keep}
    elif key == "sort_card_id_list":
        reduced[key] = [i for i in value if str(i) in keep]
    else:
        reduced[key] = value
with open(dst, "w", encoding="utf-8", newline="\n") as f:
    json.dump({"data_headers": raw["data_headers"], "data": reduced}, f, ensure_ascii=False, indent=2)
    f.write("\n")
```

```
python reduce.py page.json tests/fixtures/card_list_sample.json 10112120 10111310 90011110
```

Si on change les cartes, mettre à jour le tableau plus haut.
