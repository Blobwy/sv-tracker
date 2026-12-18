---
id: T-002
title: Trouver et documenter l'endpoint de l'API de cartes
status: done
milestone: 1
depends_on: []
created: 2026-12-04
closed: 2026-12-18
---

## Contexte

Le portail officiel `shadowverse-wb.com` est une single-page app: son HTML est vide et les cartes arrivent par une API interne que Cygames ne documente pas. Personne ne l'a documentée publiquement non plus. Il faut la trouver à la main.

Ce ticket bloque T-003 et T-004: sans la vraie structure de la réponse, on ne peut pas écrire la normalisation sans deviner, et deviner est exactement l'erreur qui a déjà fait perdre du temps avec le dataset mort.

## Critères d'acceptation

- [x] L'URL exacte de la requête qui renvoie la liste des cartes est notée dans ce ticket
- [x] Les paramètres de la requête sont identifiés (langue, set, format, pagination)
- [x] Un échantillon d'une carte complète est collé dans la section Notes
- [x] La correspondance entre les champs bruts et le modèle de `docs/ARCHITECTURE.md` est écrite
- [x] `docs/ARCHITECTURE.md` est mis à jour avec la source retenue
- [x] Si l'API officielle est inutilisable, repli documenté sur DotGG et ADR-003 mis à jour (sans objet: l'API officielle est utilisable)

## Notes

Manipulation:

1. Ouvrir `https://shadowverse-wb.com/en/deck/cardslist/` dans Chrome
2. F12, onglet Network, filtre Fetch/XHR
3. Recharger (F5), puis cliquer Search
4. Repérer la requête qui renvoie un gros JSON de cartes
5. Onglet Response pour la donnée, onglet Headers pour l'URL exacte
6. Clic droit sur la requête, Copy > Copy as cURL

À vérifier pendant qu'on y est, parce que ça détermine ce que l'app pourra faire:

- Est-ce qu'on peut demander une seule langue, ou tout arrive d'un coup
- Est-ce qu'il y a de la pagination
- Est-ce que les tokens sont inclus ou derrière un paramètre
- Est-ce que le champ image est une URL complète ou un chemin relatif à préfixer

Rester poli avec le serveur: on télécharge une fois et on garde en cache. Pas de requête à chaque chargement de l'app.

## Résultats (2026-12-17)

Source retenue: l'API interne du portail officiel (plan A d'ADR-003). Pas besoin de DotGG.

### Requête

```
GET https://shadowverse-wb.com/web/CardList/cardList?offset=0
Lang: en
```

| Paramètre | Rôle | Vérifié |
|---|---|---|
| `offset` | pagination, 30 cartes par page | oui: `offset=0` et `offset=30` renvoient chacun 30 id distincts dans `sort_card_id_list` |
| `class` | filtre de classe, valeurs 0 à 7 | relevé dans les DevTools, pas retesté |
| `cost` | filtre de coût, valeurs 0 à 10 | relevé dans les DevTools, pas retesté |
| en-tête `Lang` | langue de la réponse | oui, voir plus bas |

Total: `data.count` vaut 887. Avec 30 cartes par page, ça fait 30 pages.

### La langue vient de l'en-tête `Lang`, pas du Referer

Première hypothèse, notée en inspectant le navigateur: la langue serait déterminée par le Referer. C'est faux. Testé avec curl:

- sans Referer: japonais
- avec `Referer: https://shadowverse-wb.com/en/deck/cardslist/`: japonais, réponse identique octet pour octet à la précédente
- avec le Referer et le paramètre `?lang=en`: japonais
- avec le Referer et l'en-tête `Lang: en`: anglais (`Awed and Inspired`, set `Legends Rise`)

Le Referer et `Lang` n'ont pas été testés séparément: l'appel en anglais avait les deux. T-003 doit confirmer que `Lang: en` suffit seul. Les autres codes de langue (`fr`, `ko`, etc.) n'ont pas été testés.

### Structure de la réponse

```
data_headers.result_code     1 si succès
data.count                   887, le total toutes pages confondues
data.sort_card_id_list       les 30 card_id de la page, dans l'ordre
data.card_details            objet indexé par card_id (clé en chaîne), une entrée par carte
data.cards                   pour certaines cartes, related_card_ids et specific_effect_card_ids
data.tribe_names             correspondance id de trait -> nom affiché
data.card_set_names          correspondance card_set_id -> nom affiché
data.skill_names, data.skill_replace_text_names, data.specific_effect_card_info, data.stats_list
data.result_error_code       null si succès
```

Chaque entrée de `card_details` a trois blocs: `common` (la carte), `evo` (sa forme évoluée) et `style_card_list`.

### Échantillon (`offset=0`, `Lang: en`)

```json
{
 "common": {
  "card_id": 10201110,
  "name": "Twinblade Goblin",
  "name_ruby": "Twinblade Goblin",
  "base_card_id": 10201110,
  "card_resource_id": 102011100,
  "atk": 1,
  "life": 1,
  "flavour_text": "Specialists recently recorded evidence of a goblin dual-wielding swords. While it is not uncommon for monsters to adopt tools, the multi-tasking potential displayed is reportedly a first for goblinkind. Researchers excitedly await evolutions to come.",
  "skill_text": "<b><color=Keyword>Fanfare</color></b>: If there's a super-evolved allied follower on the field, select an enemy follower on the field and deal it 4 damage.",
  "card_set_id": 10002,
  "type": 1,
  "class": 0,
  "tribes": [0],
  "cost": 1,
  "rarity": 1,
  "cv": "Mark Whitten",
  "illustrator": "Tricky Agura",
  "questions": [],
  "is_token": false,
  "is_include_rotation": false,
  "deck_enabled_num": 3,
  "card_image_hash": "d1f95191b3004fa1a85c2d596afdc081",
  "card_banner_image_hash": "b0029b14c3864de3a0c5a6969c52d22d",
  "original_card_id": null,
  "is_starter_ability_changed": false
 },
 "evo": {
  "card_resource_id": 102011101,
  "flavour_text": "Real lucky I found me an extra sword! Now if I hack one apple down with <i>this</i> hand, and then one down with <i>that</i> hand, I got me, errrrg... one... plus one... TWO BREAKFASTS!",
  "skill_text": "<b><color=Keyword>Fanfare</color></b>: If there's a super-evolved allied follower on the field, select an enemy follower on the field and deal it 4 damage.",
  "card_image_hash": "3036569fdec54a35863591468cb2942c",
  "card_banner_image_hash": "ab4510e79fcb4851990383dbeaf9aaf6"
 },
 "style_card_list": []
}
```

### Pièges relevés

1. **Les types sont corrects.** Sur les 41 cartes de la première page, tous les champs de `common` arrivent avec un type constant: de vrais `int`, `bool` et `str`, `null` pour `original_card_id`. Les pièges 1 et 2 de `docs/ARCHITECTURE.md` (tout en chaîne, booléens `"0"`/`"1"`) décrivaient une autre source et ne s'appliquent pas ici.
2. **`card_details` contient plus que la page.** La première page a 30 id dans `sort_card_id_list`, mais 41 entrées dans `card_details`. Les 11 de plus sont des cartes liées (tokens, transformations, id en `9xxxxxxx` pour la plupart) qui reviennent sur d'autres pages. Il faut paginer sur `sort_card_id_list` et dédoublonner par `card_id`, sinon le total dépasse 887.
3. **`evo` change de type.** C'est une liste vide `[]` quand la carte n'a pas d'évolution, et un objet quand elle en a une. Un `evo["card_image_hash"]` plante sur une liste.
4. **Pas de `null` pour l'attaque et la vie.** Sur la première page, les 24 cartes de type 2, 3 et 4 ont toutes `atk: 0` et `life: 0` et un `evo` vide. Seul le type 1 a des stats et un bloc `evo` (17 cartes). Le modèle prévoit `None`: la normalisation doit le dériver du `type`.
5. **Les classes, types et raretés sont des numéros sans table de noms.** La réponse donne les noms des traits (`tribe_names`) et des sets (`card_set_names`), mais rien pour `class`, `type` et `rarity`.
6. **Pas d'URL d'image.** Seulement `card_image_hash` (32 caractères hexadécimaux) et `card_banner_image_hash`. Le bloc `evo` a ses propres hashs. Le gabarit d'URL reste à trouver (T-015).

### Correspondance avec le modèle `Card`

| Champ du modèle | Source brute | État |
|---|---|---|
| `id` | `common.card_id` (int) | direct, convertir en `str` |
| `name` | `common.name` | direct |
| `class_name` | `common.class` (0 à 7) | table à établir. Hypothèse: 0 = Neutral (Twinblade Goblin est neutre), à confirmer |
| `type` | `common.type` (1 à 4 vus) | table à établir. 1 est presque sûrement Follower (seul type avec stats et `evo`). Quatre valeurs vues pour trois types prévus: le modèle est peut-être incomplet |
| `cost` | `common.cost` (int) | direct |
| `atk` | `common.atk` (int) | `None` si ce n'est pas un follower |
| `life` | `common.life` (int) | `None` si ce n'est pas un follower |
| `rarity` | `common.rarity` (1 à 4) | table à établir |
| `tribes` | `common.tribes` (liste d'id) | via `data.tribe_names`; l'id 0 vaut `-`, donc à exclure |
| `set_name` | `common.card_set_id` | via `data.card_set_names` |
| `is_token` | `common.is_token` (bool) | direct |
| `image_url` | `common.card_image_hash` | gabarit d'URL inconnu, voir T-015 |

Champs bruts sans équivalent dans le modèle, à considérer pour T-004: `deck_enabled_num` (nombre max de copies par deck, utile au calcul de pige), `skill_text`, `evo`, `is_include_rotation`.
