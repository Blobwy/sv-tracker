---
id: T-005
title: Afficher la grille de cartes
status: todo
milestone: 1
depends_on: [T-004, T-015]
created: 2026-12-04
closed:
---

## Contexte

Premier écran réel. Objectif pédagogique autant que fonctionnel: comprendre comment Qt assemble des widgets dans une mise en page. Aucune interactivité dans ce ticket.

## Critères d'acceptation

- [ ] `sv_tracker/ui/card_tile.py` affiche une carte: image, nom, coût
- [ ] `sv_tracker/ui/main_window.py` affiche les cartes dans une grille qui défile
- [ ] Les tokens sont exclus de l'affichage
- [ ] Le nombre de cartes affichées est visible dans la fenêtre
- [ ] Les images viennent de `assets/`, aucun accès réseau depuis l'interface
- [ ] La fenêtre reste utilisable au redimensionnement
- [ ] L'ouverture prend moins de trois secondes

## Critères reportés

Volontairement hors scope ici, pour garder le ticket petit:

- Filtres et recherche: T-006 et T-007
- Chargement progressif au défilement: seulement si c'est lent
- Mise en page soignée: plus tard

## Notes

Squelette:

```python
from PySide6.QtWidgets import QWidget, QLabel, QVBoxLayout, QGridLayout, QScrollArea
from PySide6.QtGui import QPixmap


class CardTile(QWidget):
    def __init__(self, card):
        super().__init__()
        ...


def build_grid(cards, columns: int = 6) -> QWidget:
    container = QWidget()
    layout = QGridLayout(container)

    for index, card in enumerate(cards):
        row, column = divmod(index, columns)
        ...

    return container
```

Le `QScrollArea` est obligatoire, sinon la fenêtre essaie de s'agrandir pour contenir deux cents cartes. Ne pas oublier `setWidgetResizable(True)`, sans quoi le contenu ne s'ajuste pas et c'est le piège classique du débutant en Qt.

Redimensionner chaque `QPixmap` une seule fois à la construction de la tuile, pas à chaque affichage.

Si deux cents widgets d'un coup rendent l'ouverture lente, limiter temporairement avec une tranche et noter ici qu'il faudra traiter la question, probablement avec un `QListView` et un modèle plutôt qu'une grille de widgets.
