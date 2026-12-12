---
id: T-001
title: Initialiser le projet Python et le dépôt Git
status: todo
milestone: 1
depends_on: []
created: 2026-12-04
closed:
---

## Contexte

Point de départ. Environnement virtuel, structure de paquet, dépôt Git, et une fenêtre vide qui s'ouvre pour prouver que PySide6 fonctionne sur la machine.

## Critères d'acceptation

- [ ] `python --version` renvoie 3.12 ou plus
- [ ] Dossier `sv-tracker` créé, environnement virtuel `.venv` dedans, activé
- [ ] `pip install PySide6 requests` passe, et `pip freeze > requirements.txt` est fait
- [ ] La structure de paquet existe (voir Notes)
- [ ] `python -m sv_tracker` ouvre une fenêtre vide avec un titre
- [ ] `.gitignore` contient au minimum `.venv/`, `__pycache__/`, `assets/`, `*.pyc`
- [ ] Les fichiers d'organisation sont en place à la racine
- [ ] `git status` ne montre ni `.venv` ni `__pycache__`
- [ ] Premier commit fait, dépôt distant créé sur GitHub, `git push` effectué
- [ ] Projet ouvert dans PyCharm ou WebStorm via Open sur le dossier, avec `.venv` reconnu comme interpréteur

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
