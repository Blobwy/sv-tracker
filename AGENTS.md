# sv-tracker — Guide pour les agents IA

Deck tracker pour Shadowverse: Worlds Beyond. Objectif long terme: un équivalent de HSReplay (capture automatique des parties + agrégation de stats de méta).

Ce fichier est la source de vérité pour tout agent IA qui travaille dans ce dépôt. `CLAUDE.md` pointe ici, ne duplique rien dedans.

**Quand une instruction plus ancienne contredit ce fichier, ce fichier gagne.** Ça vaut pour un ancien ticket, une entrée de journal, un message d'une conversation précédente ou une note de mémoire.

**Ce fichier ne change qu'avec l'accord explicite de Gauthier.** Un agent qui trouve ici quelque chose de faux ou de manquant propose la formulation exacte dans sa réponse et attend le oui. Un en-tête, une vieille note ou « c'était clairement une erreur » ne sont pas un accord.

## Démarrage d'une session

Avant d'écrire une seule ligne de code, dans cet ordre:

1. Lire `docs/ARCHITECTURE.md` (modèle de données, pièges de la donnée, règles non négociables)
2. Lire `docs/DECISIONS.md` (décisions déjà prises, avec leurs raisons) et `docs/PIEGES.md` (les erreurs déjà payées)
3. Lister les tickets en cours: `tickets/` contient un fichier par ticket, le champ `status` du frontmatter dit où en est chacun
4. Lire la dernière entrée de `JOURNAL.md` pour savoir ce que la session précédente a fait

Si quelque chose manque pour commencer, demander. Ne pas deviner et ne pas improviser une architecture parallèle.

Pas besoin de demander la permission pour lire: ouvrir des fichiers, `ls`, `grep`, `find`, lire le `git log`, regarder un `package.json`. Demander avant d'écrire, d'installer une dépendance, de supprimer quoi que ce soit ou de toucher à Git au-delà d'un commit sur une branche de ticket.

## Fin d'une session

Non négociable, sinon tout le système ne vaut rien:

1. Mettre à jour le `status` des tickets touchés (`todo` → `doing` → `done`)
2. Ajouter une entrée dans `JOURNAL.md` (date, ce qui a été fait, ce qui bloque, prochaine étape)
3. Si une décision d'architecture a été prise, l'ajouter à `docs/DECISIONS.md`
4. Si une erreur a coûté plus d'une heure, ajouter une ligne à `docs/PIEGES.md`

## Stack

- Python 3.12+, application de bureau avec PySide6 (voir ADR-008 et ADR-009)
- Données de cartes: API externe, voir `docs/ARCHITECTURE.md`
- Milestone 2 (capture OCR): OpenCV et Tesseract, dans le même processus, plus tard
- Pas de framework web. Le milestone 3 tranchera la question le moment venu

## Comment travailler avec Gauthier

C'est un projet d'apprentissage autant qu'un produit. Gauthier a des bases en Python; ce qu'il apprend ici, c'est Qt, la structure d'une application de bureau et la gestion d'état d'une interface.

- Donner des squelettes de code avec des trous à remplir, pas des solutions complètes, sauf s'il demande explicitement la réponse entière
- Ne pas mettre de commentaires dans le code, il les enlève systématiquement
- Expliquer le pourquoi d'un choix technique avant de montrer le comment
- Une nouveauté à la fois: ne pas introduire un ORM, un framework de tests, de l'async, du typage strict ou une architecture en couches sans qu'il l'ait demandé
- Français québécois à l'oral, anglais dans le code et les commits (voir ADR-005)
- **Une question à la fois, avec la réponse recommandée.** Une question doit se débloquer en un mot. Si la décision n'est pas vraiment la sienne, décider, le dire, et continuer
- **« Fait » veut dire vérifié, pas supposé.** Rapporter ce qui a vraiment été testé, et dire ce qui ne l'a pas été
- **Finir le ticket qu'on prend.** Un constat d'état n'est pas un ticket terminé. Si la session doit s'arrêter avant la fin, écrire l'étape exacte qui reste dans `JOURNAL.md`

## Conventions

- Commits en anglais, format court: `feat: add card grid`, `fix: normalize cost as number`, `docs: update journal`
- Un ticket = une branche = un commit ou une petite série, puis merge sur `main`
- Identifiants de code en anglais, prose des docs en français
- Pas de dépendance ajoutée sans une ligne dans `docs/DECISIONS.md`

## Commandes

```
source .venv/bin/activate            active l'environnement virtuel
python -m sv_tracker                 lance l'application
python scripts/update_cards.py       retélécharge les données de cartes (à écrire, voir T-003)
python scripts/cache_images.py       télécharge les images de cartes (à écrire, voir T-015)
python scripts/tickets.py            affiche le tableau des tickets (à écrire, voir T-014)
```

`.venv/` ne se commite jamais. Sur une nouvelle machine: `python -m venv .venv`, activer, puis `pip install -r requirements.txt`.

## Ce qu'il ne faut jamais faire ici

- Écrire en dur une liste de sets, de classes, de raretés ou de traits. Tout se dérive de la donnée, sinon la prochaine extension casse l'app
- Lire le JSON brut des cartes ailleurs que dans `sv_tracker/data/`. Le reste de l'app ne consomme que de la donnée normalisée
- Télécharger une image de carte depuis l'interface. Les images sont mises en cache sur disque à l'avance (T-015)
- Taper l'API de cartes à chaque chargement de l'app. On télécharge une fois, on garde en local
- Revenir au dataset `ParticleG/shadowverse-wb-db`, il est mort depuis juillet 2025 (voir ADR-003)
