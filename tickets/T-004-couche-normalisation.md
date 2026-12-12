---
id: T-004
title: Écrire la couche de normalisation des cartes
status: todo
milestone: 1
depends_on: [T-002, T-003]
created: 2026-12-04
closed:
---

## Contexte

Le ticket le plus important du milestone 1. Cette couche est la frontière unique entre la donnée brute d'une API externe et le reste de l'application. Si elle est bien faite, un changement de source ou de format est une modification locale. Si elle est contournée, le format brut se répand partout et chaque changement d'API devient une réécriture.

Les pièges à absorber sont dans `docs/ARCHITECTURE.md`: tout en chaînes de caractères, booléens `"0"` / `"1"` qui sont vrais en Python, noms internes de classes différents des noms affichés.

## Critères d'acceptation

- [ ] `sv_tracker/data/normalize.py` transforme une carte brute en `Card`
- [ ] `Card` est une `dataclass(frozen=True)` conforme au modèle de `docs/ARCHITECTURE.md`
- [ ] `cost`, `atk` et `life` sortent en `int` ou `None`, jamais en `str`
- [ ] `is_token` sort en `bool`
- [ ] `class_name` est le nom affiché (Abysscraft, Portalcraft, etc.)
- [ ] `image_url` est une URL complète
- [ ] `sv_tracker/data/cards.py` expose la liste normalisée et les listes dérivées (sets, classes, raretés)
- [ ] Aucune liste de valeurs n'est écrite en dur, sauf la table de traduction des classes
- [ ] Rien hors de `sv_tracker/data/` ne lit `cards.raw.json`

## Notes

Squelette:

```python
from dataclasses import dataclass

CLASS_NAMES = {
    "elf": "Forestcraft",
    "royal": "Swordcraft",
    "witch": "Runecraft",
    "dragon": "Dragoncraft",
    "nightmare": "Abysscraft",
    "bishop": "Havencraft",
    "nemesis": "Portalcraft",
    "neutral": "Neutral",
}


@dataclass(frozen=True)
class Card:
    id: str
    name: str
    class_name: str
    type: str
    cost: int
    atk: int | None
    life: int | None
    rarity: str
    tribes: tuple[str, ...]
    set_name: str
    is_token: bool
    image_url: str


def to_int_or_none(value) -> int | None:
    ...


def normalize_card(raw: dict) -> Card:
    return Card(
        id=,
        name=,
        class_name=,
        type=,
        cost=,
        atk=,
        life=,
        rarity=,
        tribes=,
        set_name=,
        is_token=,
        image_url=,
    )
```

`CLASS_NAMES` ressemble à une liste écrite en dur et c'est une exception assumée: ce n'est pas une liste de valeurs qui change avec les extensions, c'est une table de traduction entre deux vocabulaires. Si une nouvelle classe apparaît un jour, il faudra l'ajouter, et c'est normal.

`tribes` est un `tuple` et non une `list` parce que la dataclass est gelée: une liste est modifiable, donc la carte ne serait plus vraiment immuable.

Question à trancher en écrivant la fonction: que fait-on d'une carte dont un champ attendu est absent? La laisser à `None` et continuer, ou lever une exception? Les deux se défendent. Noter le choix ici.

Pour les listes dérivées dans `cards.py`, le patron est toujours le même:

```python
sets = sorted({card.set_name for card in cards})
```
