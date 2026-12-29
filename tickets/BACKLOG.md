# Backlog

Tickets pas encore détaillés. Ils restent en une ligne jusqu'au moment où on les prend, puis on crée le fichier `T-XXX-*.md` complet.

Détailler un ticket qu'on ne touchera pas avant trois semaines est du gaspillage: les contraintes auront changé d'ici là.

## Milestone 1 — Companion manuel

| id | titre | dépend de |
|---|---|---|
| T-006 | Filtres dérivés de la donnée: classe, set, coût, type, rareté | T-005 |
| T-007 | Recherche par nom | T-005 |
| T-008 | Construction de deck: ajout, retrait, max 3 copies, limite de 40 cartes, une seule classe plus Neutral | T-006 |
| T-009 | Courbe de mana du deck en cours | T-008 |
| T-010 | Mode partie: charger un deck, retirer les cartes jouées ou piochées, afficher ce qui reste | T-008 |
| T-011 | Calcul des probabilités de pige au prochain tour | T-010 |
| T-012 | Sauvegarde locale des decks | T-008 |
| T-013 | Import et export de deck par code | T-008 |
| T-014 | Script `python scripts/tickets.py` qui affiche le tableau des tickets | — |
| T-016 | Fenêtre overlay: sans bordure, semi-transparente, toujours au-dessus du jeu | T-010 |
| T-017 | Prendre en compte automatiquement les nouvelles extensions: détecter un nouveau set (`data.count` ou `card_set_names` différents du fichier local), puis mettre à jour cartes et images | T-003, T-015 |

## Milestone 2 — Capture automatique

Pas avant que le milestone 1 soit utilisable en vraie partie.

| id | titre | dépend de |
|---|---|---|
| T-050 | Spike: vérifier qu'on peut lire le nom d'une carte sur une capture d'écran par OCR | T-010 |
| T-051 | Décider entre OCR sur le texte et template matching sur les images de cartes | T-050 |

Le spike T-050 est le point de risque principal de tout le projet. Il doit être fait tôt, en petit, avant d'investir dans le milestone 2.

## Milestone 3 — Agrégation

Rien à détailler. Ce milestone n'existe pas avant que le milestone 2 produise de la donnée. Construire un backend d'agrégation avant d'avoir des parties à agréger, c'est se retrouver avec une base de données vide et personne pour la remplir.
