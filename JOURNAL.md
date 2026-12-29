# Journal

Une entrée par session de travail, la plus récente en haut. Ce fichier existe pour qu'une nouvelle conversation sache où on en est sans avoir à tout réexpliquer.

Format: date, qui (humain seul, ou avec quel agent), ce qui a été fait, ce qui bloque, prochaine étape.

---

## 2026-12-28 — Gauthier + Claude

**Fait**
- Attribution Claude désactivée au niveau du dépôt (`.claude/settings.json`), pour ne plus refaire le réglage global sur chaque machine. Aucun ticket touché
- Set 11 « Winterfest Wonders » sorti le 2026-12-23 (79 cartes, `card_set_id` 10011, information de Gauthier, pas revérifiée contre l'API): les chiffres de T-002 (887 cartes, 30 pages) et le « 30 pages » de T-003 plus bas sont périmés. T-002 reste fermé tel quel; T-003 doit dériver le nombre de pages de `data.count`
- `card_set_id` semble suivre le motif 10000 + numéro du set: 10002 pour le set 2, 10004 pour le set 4, 10011 pour le set 11. Le `card_set_names` de la fixture va dans le même sens (10000 « Basic », puis 10001 à 10010), mais il y a des valeurs hors motif (90000 pour le token Fairy, 81001 et 81002 ailleurs dans l'échantillon). Piste à garder pour les identifiants numériques, avec une limite: les noms de sets arrivent déjà dans `data.card_set_names`, et les tables laissées ouvertes par T-002 sont `class`, `type` et `rarity`, que ce motif n'éclaire pas directement
- `docs/ARCHITECTURE.md`: total de cartes retiré (il change à chaque set, à lire dans `data.count`), piège 5 mis à jour avec le Set 11
- T-017 ajouté au backlog: prise en compte automatique des nouvelles extensions, à détailler plus tard

**Bloqué**
- Rien de nouveau, voir l'entrée du 2026-12-18

**Prochaine étape**
- T-003: script de téléchargement des 30 pages, en confirmant d'abord que `Lang: en` suffit sans Referer

---

## 2026-12-18 — Gauthier + Claude

**Fait**
- T-002 fermé: l'API interne du portail officiel est retenue (`/web/CardList/cardList`, pagination par `offset`, 887 cartes). Endpoint relevé par Gauthier dans les DevTools, puis vérifié par Claude avec quatre appels curl
- Correction en cours de route: la langue vient de l'en-tête `Lang: en`, pas du Referer comme supposé au départ
- `docs/ARCHITECTURE.md`: source retenue documentée, pièges 1 et 2 marqués comme propres à l'ancienne source, quatre nouveaux pièges (cartes liées dans `card_details`, `evo` qui change de type, `atk`/`life` à 0, pas d'URL d'image)
- `tests/fixtures/card_list_sample.json`: réponse brute réduite à trois cartes (follower avec evo, sort, token), avec un README qui explique la provenance et comment en refaire un

**Bloqué**
- Rien pour T-003. Pour T-004, les tables de `class`, `type` et `rarity` (numéros sans noms) restent à établir
- T-015: le gabarit d'URL des images, à partir de `card_image_hash`, n'est pas connu

**Prochaine étape**
- T-003: script de téléchargement des 30 pages, en confirmant d'abord que `Lang: en` suffit sans Referer

---

## 2026-12-17 — Gauthier + Claude

**Fait**
- T-001 fermé: projet Python en place, fenêtre PySide6 vérifiée (titre, taille, lancement par `python -m sv_tracker`), dépôt poussé sur GitHub, `.venv` reconnu par PyCharm. Le travail avait été fait entre deux sessions sans entrée de journal ni changement de statut
- `docs/ARCHITECTURE.md`: deux restes de l'époque React corrigés (`src/data/` devient `sv_tracker/data/`, `normalize.js` devient `normalize.py`)
- Attribution Claude désactivée dans les commits et les PR (réglage global de Claude Code, hors dépôt)

**Bloqué**
- T-002: la source de données n'est toujours pas confirmée

**Prochaine étape**
- T-002: DevTools sur `shadowverse-wb.com/en/deck/cardslist/`, noter l'URL et coller un échantillon de carte dans le ticket

---

## 2026-12-08 — Gauthier + Claude

**Fait**
- Bascule de React vers Python et PySide6 (ADR-008), avant d'avoir écrit la moindre ligne de code
- Choix de PySide6 plutôt que PyQt6 pour la licence LGPL (ADR-009)
- Ajout de `docs/PIEGES.md`, de la clause de précédence et de la protection d'`AGENTS.md`, inspirées d'un guide de session en production
- T-001, T-003, T-004 et T-005 réécrits pour Python; T-015 (cache d'images) et T-016 (overlay) ajoutés

**Bloqué**
- Toujours T-002: la source de données n'est pas confirmée. Le travail de T-002 et T-004 est identique quel que soit le langage, donc le changement de pile n'a rien coûté.

**Prochaine étape**
- T-001 sur le poste fixe: venv, structure de paquet, fenêtre vide, premier commit
- T-002: DevTools sur le portail officiel

---

## 2026-12-04 — Gauthier + Claude

**Fait**
- Mise en place du système d'organisation du dépôt: `AGENTS.md`, `docs/ARCHITECTURE.md`, `docs/DECISIONS.md`, `tickets/`, ce journal
- Six décisions d'architecture consignées (ADR-001 à ADR-006)
- Backlog du milestone 1 écrit, tickets T-001 à T-005 détaillés

**Bloqué**
- La source de données n'est pas encore confirmée. L'API interne du portail officiel doit être trouvée via les DevTools (T-002). Tant que ce n'est pas fait, la couche de normalisation ne peut pas être écrite contre une vraie structure.

**Prochaine étape**
- T-001: initialiser le projet Vite + React et faire le premier commit
- T-002: trouver l'endpoint de l'API et coller un échantillon de la réponse dans le ticket
