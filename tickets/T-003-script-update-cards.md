---
id: T-003
title: Écrire le script de mise à jour des cartes
status: todo
milestone: 1
depends_on: [T-002]
created: 2026-12-04
closed:
---

## Contexte

Un fichier de cartes téléchargé une fois à la main devient périmé à la prochaine extension. Le but est que l'arrivée d'un Set 9 soit une commande de cinq secondes, pas un chantier.

## Critères d'acceptation

- [ ] `scripts/update_cards.py` existe
- [ ] Le script télécharge la donnée et l'écrit dans `sv_tracker/data/cards.raw.json`
- [ ] Le script affiche un résumé: nombre total de cartes, nombre par set
- [ ] Le script sort avec un code non nul et un message clair si la requête échoue
- [ ] Relancer le script deux fois de suite ne casse rien
- [ ] Le fichier téléchargé est commité dans le dépôt
- [ ] Le script se lance depuis la racine du projet sans dépendre du dossier courant

## Notes

Squelette, les trous sont à remplir:

```python
import json
import sys
from collections import Counter
from pathlib import Path

import requests

URL = ""
OUT = Path(__file__).resolve().parent.parent / "sv_tracker" / "data" / "cards.raw.json"


def main() -> int:
    try:
        response = requests.get(URL, timeout=30)
        response.raise_for_status()
    except requests.RequestException as error:
        print(f"", file=sys.stderr)
        return 1

    data = response.json()
    cards =

    OUT.write_text(json.dumps(cards, indent=2, ensure_ascii=False), encoding="utf-8")

    by_set = Counter()
    for card in cards:
        pass

    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

Le résumé par set n'est pas cosmétique: c'est ce qui permet de voir d'un coup d'œil qu'un nouveau set est bien arrivé, ou que l'API a changé et renvoie moins de cartes qu'avant.

Le fichier s'appelle `cards.raw.json` et non `cards.json` pour une raison: ce qui sort de l'API est brut, non normalisé, et rien dans l'application ne doit le lire directement sauf `normalize.py`.

`Path(__file__).resolve().parent.parent` plutôt qu'un chemin relatif: le script doit marcher peu importe d'où on le lance.

Rester poli avec le serveur. Un seul appel, le résultat est gardé sur disque.
