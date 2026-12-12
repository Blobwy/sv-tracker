---
id: T-015
title: Télécharger et mettre en cache les images de cartes
status: todo
milestone: 1
depends_on: [T-004]
created: 2026-12-08
closed:
---

## Contexte

Ticket qui n'existait pas dans la version web du plan, et c'est la vraie différence entre une application de bureau et une page web.

Dans un navigateur, `<img src="https://...">` télécharge et affiche tout seul, en arrière-plan, sans rien écrire. En Qt, un `QPixmap` lit un fichier local ou des octets déjà en mémoire. Télécharger pendant le rendu gèle l'interface pendant toute la durée du téléchargement, et avec deux cents cartes à l'écran, c'est inutilisable.

Donc les images sont téléchargées à l'avance, une fois, et l'interface ne lit que des fichiers locaux.

## Critères d'acceptation

- [ ] `scripts/cache_images.py` télécharge les images dans `assets/cards/`
- [ ] Une image déjà présente n'est pas retéléchargée
- [ ] Le script peut être interrompu et repris sans tout recommencer
- [ ] Une pause entre les requêtes, pour ne pas marteler le serveur
- [ ] Le script affiche sa progression et un résumé final (téléchargées, déjà là, échouées)
- [ ] `sv_tracker/data/images.py` donne le chemin local d'une carte à partir de son id
- [ ] `images.py` renvoie une image de remplacement si le fichier est absent, sans planter
- [ ] `assets/` est dans le `.gitignore`

## Notes

Les images ne sont pas commitées: deux cents fichiers régénérables n'ont rien à faire dans l'historique Git. C'est l'inverse de `cards.raw.json`, qui est petit et qu'on garde pour que le projet marche même si l'API tombe.

Squelette:

```python
import time
from pathlib import Path

import requests

ASSETS = Path(__file__).resolve().parent.parent / "assets" / "cards"
DELAY = 0.2


def cache_all(cards) -> None:
    ASSETS.mkdir(parents=True, exist_ok=True)

    for card in cards:
        destination = ASSETS / f"{card.id}.png"

        if destination.exists():
            continue

        ...

        time.sleep(DELAY)
```

Point d'attention: vérifier l'extension réelle des images servies par l'API avant de fixer `.png`. Si ce sont des `.jpg`, écrire du PNG dans un fichier nommé `.png` fonctionne quand même avec Qt, mais c'est une confusion à éviter.

Écrire d'abord dans un fichier temporaire puis le renommer, sinon un script interrompu en plein téléchargement laisse une image tronquée que la reprise considérera comme déjà faite.
