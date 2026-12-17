---
id: T-001
title: Initialiser le projet Python et le dépôt Git
status: done
milestone: 1
depends_on: []
created: 2026-12-04
closed: 2026-12-17
---

## Contexte

Point de départ. Environnement virtuel, structure de paquet, dépôt Git, et une fenêtre vide qui s'ouvre pour prouver que PySide6 fonctionne sur la machine.

## Critères d'acceptation

- [x] `python --version` renvoie 3.12 ou plus
- [x] Dossier `sv-tracker` créé, environnement virtuel `.venv` dedans, activé
- [x] `pip install PySide6 requests` passe, et `pip freeze > requirements.txt` est fait
- [x] La structure de paquet existe (voir Notes)
- [x] `python -m sv_tracker` ouvre une fenêtre vide avec un titre
- [x] `.gitignore` contient au minimum `.venv/`, `__pycache__/`, `assets/`, `*.pyc`
- [x] Les fichiers d'organisation sont en place à la racine
- [x] `git status` ne montre ni `.venv` ni `__pycache__`
- [x] Premier commit fait, dépôt distant créé sur GitHub, `git push` effectué
- [x] Projet ouvert dans PyCharm ou WebStorm via Open sur le dossier, avec `.venv` reconnu comme interpréteur

## Vérification (2026-12-17)

- `.venv`: Python 3.13.7
- `requirements.txt`: PySide6 6.12.1, requests 2.34.2
- Fenêtre ouverte par script: visible, titre `My Shadowverse Deck Tracker`, 1200 x 800
- `python -m sv_tracker` lancé 5 secondes: aucune erreur, tué par le timeout
- `.gitignore` couvre `.venv/`, `__pycache__/`, `*.py[cod]`, `assets/`; `git ls-files` ne liste ni `.venv` ni `__pycache__`
- `main` suivait `origin/main` sur `github.com/Blobwy/sv-tracker`
- `.idea/misc.xml` pointe sur `.venv` comme interpréteur Python

## Notes

Séquence:

```
mkdir sv-tracker && cd sv-tracker
python -m venv .venv
source .venv/bin/activate
pip install PySide6 requests
pip freeze > requirements.txt
```

Sous Windows, l'activation est `.venv\Scripts\activate`.

Structure minimale à créer:

```
sv_tracker/
  __init__.py
  __main__.py
  data/__init__.py
  ui/__init__.py
scripts/
```

Attention à la différence entre `sv-tracker` (le dossier du projet, avec un tiret) et `sv_tracker` (le paquet Python, avec un souligné). Un nom de paquet ne peut pas contenir de tiret.

`__main__.py`, le squelette à remplir:

```python
import sys
from PySide6.QtWidgets import QApplication, QMainWindow


class MainWindow(QMainWindow):
    def __init__(self):
        super().__init__()
        self.setWindowTitle("")
        self.resize(1200, 800)


def main():
    app = QApplication(sys.argv)
    window = MainWindow()
    window.show()
    sys.exit(app.exec())


if __name__ == "__main__":
    main()
```

Le `.gitignore` n'est pas généré automatiquement ici, contrairement à Vite. Il faut l'écrire. C'est le piège principal de ce ticket: un `.venv` commité, c'est des milliers de fichiers dans le dépôt.

Git:

```
git init
git add .
git status
git commit -m "chore: scaffold python project with agent docs"
git remote add origin git@github.com:Blobwy/sv-tracker.git
git branch -M main
git push -u origin main
```

Créer le dépôt GitHub vide, sans README, sinon conflit au premier push.
