# Architecture

## Les trois milestones

| Milestone | Quoi | Stack | État |
|---|---|---|---|
| 1 | Companion manuel: deck chargé, clics sur les cartes jouées, calcul de ce qui reste et des probabilités de pige | Python/PySide6 | en cours |
| 2 | Capture automatique par vision (screenshots + template matching + OCR), puis fenêtre overlay par-dessus le jeu | OpenCV, Tesseract, même processus | pas commencé |
| 3 | Agrégation: backend qui collecte les parties de plusieurs joueurs et sort des stats de méta | à décider | pas commencé |

Chaque milestone est utile seul. Le milestone 3 ne doit pas être commencé avant que le 2 produise de la donnée, sinon on bâtit une base de données vide.

## La couche de données

Règle centrale du projet: la source de données va changer. Elle a déjà changé une fois. Tout ce qui sait d'où vient la donnée est isolé dans `sv_tracker/data/`.

```
sv_tracker/
  __init__.py
  __main__.py          point d'entrée: python -m sv_tracker
  data/
    fetch_cards.py     le seul fichier qui connaît l'URL de l'API
    normalize.py       traduit le format brut vers le format interne
    cards.py           expose la donnée normalisée au reste de l'app
    images.py          résout un id de carte vers un fichier image local
  ui/
    main_window.py
    card_tile.py
scripts/
  update_cards.py
  cache_images.py
assets/
  cards/               images téléchargées, non commitées
```

Le reste de l'application importe uniquement depuis `cards.py` et ne voit jamais le JSON brut. Quand l'API change de format ou qu'on change de source, il y a deux fichiers à modifier, pas quarante.

## Les images sont un problème de bureau, pas de navigateur

Différence importante avec une application web: dans un navigateur, `<img src="https://...">` télécharge et affiche tout seul. En Qt, rien de tel. Un `QPixmap` lit un fichier local ou des octets en mémoire, et télécharger pendant le rendu gèle l'interface.

Donc: les images sont téléchargées **à l'avance** par `scripts/cache_images.py` dans `assets/cards/`, et l'interface ne lit que des fichiers locaux. Les images ne sont pas commitées, elles sont régénérables. `assets/` va dans le `.gitignore`.

## Modèle de données interne

Format cible après normalisation. Les types comptent: la source renvoie tout en chaînes de caractères.

Une `dataclass` gelée (`@dataclass(frozen=True)`), pas un dictionnaire: les attributs se complètent dans l'éditeur, une faute de frappe lève une erreur au lieu de renvoyer `None`, et une carte ne peut pas être modifiée par accident.

```
Card
  id         str
  name       str
  class_name str          nom affiché, ex. "Abysscraft"
  type       str          "Follower" | "Spell" | "Amulet"
  cost       int
  atk        int | None
  life       int | None
  rarity     str
  tribes     tuple[str, ...]
  set_name   str
  is_token   bool
  image_url  str
```

## Sources de données

| Source | État | Rôle |
|---|---|---|
| Portail officiel `shadowverse-wb.com` | API interne non documentée, trouvée et testée le 2026-12-17 (T-002) | **retenue** |
| API DotGG `api.dotgg.gg/cgfw/getcards?game=shadowverse` | publique, documentée sur dotgg.gg/api, fournie sans garantie | secours, non utilisé |
| `ParticleG/shadowverse-wb-db` | mort (dernier commit juillet 2025, Set 1 seulement) | rejeté |

Source retenue:

```
GET https://shadowverse-wb.com/web/CardList/cardList?offset=0
Lang: en
```

- Pagination par `offset`, 30 cartes par page. Le total est dans `data.count` et change à chaque set: en dériver le nombre de pages, ne jamais l'écrire en dur
- La langue vient de l'en-tête HTTP `Lang`. Sans lui, la réponse est en japonais
- Les cartes sont dans `data.card_details`, un objet indexé par `card_id`, avec un bloc `common` par carte
- Les noms des sets et des traits arrivent dans la réponse (`data.card_set_names`, `data.tribe_names`)

Le détail, un échantillon complet et la correspondance avec le modèle `Card` sont dans `tickets/T-002-trouver-source-donnees.md`.

Rester poli avec le serveur: une seconde entre deux requêtes, et on télécharge une fois pour garder en local. Mêmes règles pour DotGG si on y revient.

## Pièges connus

Ces pièges ont coûté du temps. Les relire avant de toucher à la couche de données.

1. **Tout est en chaîne de caractères (ancienne source seulement).** Un coût de 7 arrivait comme `"7"`, pas `7`. L'API officielle renvoie de vrais `int`, `bool` et `null`: ce piège ne s'applique pas à elle. Il reste ici pour le jour où on changerait de source. Dans tous les cas, les conversions se font dans `normalize.py`, jamais ailleurs.
2. **Les booléens sont `"0"` / `"1"` (ancienne source seulement).** Une chaîne non vide est vraie en Python: `bool("0")` vaut `True`, donc `if raw["is_token"]:` est toujours vrai. L'API officielle renvoie de vrais booléens. Même remarque qu'au point 1.
3. **Les noms internes de classes ne sont pas les noms affichés.** L'API officielle renvoie `class` sous forme de numéro (0 à 7), sans table de noms: la correspondance reste à établir (T-004). La table ci-dessous, notée avant T-002, donne les identifiants hérités du premier Shadowverse et les noms affichés; elle n'a pas été revérifiée contre l'API:

| Interne | Affiché |
|---|---|
| `elf` | Forestcraft |
| `royal` | Swordcraft |
| `witch` | Runecraft |
| `dragon` | Dragoncraft |
| `nightmare` | Abysscraft |
| `bishop` | Havencraft |
| `nemesis` | Portalcraft |
| `neutral` | Neutral |

4. **Les tokens ne sont pas des cartes jouables.** Ce sont les jetons générés en partie. Ils doivent être exclus de la construction de deck, mais gardés en base parce que le milestone 2 devra les reconnaître à l'écran.
5. **Les sets sortent souvent.** Le jeu était au Set 6 en avril 2026 et au Set 11 le 23 décembre 2026. Rien dans le code ne doit supposer une liste de sets fixe.
6. **Une page contient plus de cartes que la page.** `data.card_details` inclut les cartes liées (tokens, transformations) en plus des 30 de la page: 41 entrées pour 30 id sur la première page. Paginer sur `data.sort_card_id_list` et dédoublonner par `card_id`.
7. **`evo` change de type.** Liste vide `[]` sans évolution, objet avec évolution. Tester avant d'indexer.
8. **Pas de `None` pour l'attaque et la vie.** Les cartes qui ne sont pas des followers ont `atk: 0` et `life: 0`. Le `None` du modèle se dérive du type dans `normalize.py`.
9. **Pas d'URL d'image.** L'API donne `card_image_hash` (32 caractères hexadécimaux), et le bloc `evo` a le sien. Le gabarit d'URL reste à trouver (T-015).

## Règles non négociables

- Toute liste de valeurs (sets, classes, raretés, coûts, traits) se dérive de la donnée chargée, par exemple `sorted({c.set_name for c in cards})`. Jamais une liste écrite à la main.
- `sv_tracker/data/` est la seule frontière avec le monde extérieur. Un widget ne fait jamais de requête réseau.
- La donnée de cartes est versionnée dans le dépôt pour l'instant, pour que le projet fonctionne même si l'API tombe.
