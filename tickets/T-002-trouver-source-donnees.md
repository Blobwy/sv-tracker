---
id: T-002
title: Trouver et documenter l'endpoint de l'API de cartes
status: todo
milestone: 1
depends_on: []
created: 2026-12-04
closed:
---

## Contexte

Le portail officiel `shadowverse-wb.com` est une single-page app: son HTML est vide et les cartes arrivent par une API interne que Cygames ne documente pas. Personne ne l'a documentée publiquement non plus. Il faut la trouver à la main.

Ce ticket bloque T-003 et T-004: sans la vraie structure de la réponse, on ne peut pas écrire la normalisation sans deviner, et deviner est exactement l'erreur qui a déjà fait perdre du temps avec le dataset mort.

## Critères d'acceptation

- [ ] L'URL exacte de la requête qui renvoie la liste des cartes est notée dans ce ticket
- [ ] Les paramètres de la requête sont identifiés (langue, set, format, pagination)
- [ ] Un échantillon d'une carte complète est collé dans la section Notes
- [ ] La correspondance entre les champs bruts et le modèle de `docs/ARCHITECTURE.md` est écrite
- [ ] `docs/ARCHITECTURE.md` est mis à jour avec la source retenue
- [ ] Si l'API officielle est inutilisable, repli documenté sur DotGG et ADR-003 mis à jour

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
