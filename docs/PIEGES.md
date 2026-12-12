# Pièges qui coûtent du temps

Ce fichier est fait pour grossir. Chaque fois qu'un bogue ou une fausse piste coûte plus d'une heure, il mérite une ligne ici, avec la date et ce qui s'est réellement passé.

C'est le seul fichier du dépôt qui a le droit de devenir long. Il n'est pas écrit à l'avance: il se remplit par accident.

Les pièges spécifiques à la donnée de cartes sont dans `ARCHITECTURE.md`. Ici, c'est tout le reste.

---

## Universels

Ceux-là sont vrais dans n'importe quel projet. Ils viennent de l'expérience d'un projet en production, pas de celle de ce dépôt, et ils valent quand même.

- **Un zéro n'est pas un résultat.** Avant de croire « 0 erreur », « 0 résultat » ou « 0 carte trouvée », prouver que la même commande trouve quelque chose qu'elle devrait trouver. Un filtre cassé et une liste vide donnent exactement le même affichage. Ce piège trompe tout le monde, tout le temps.

- **Enchaîner les étapes avec `&&`, jamais avec `;`.** `a && b && c` s'arrête à la première erreur. `a; b; c` continue et peut livrer le résultat de l'étape précédente comme s'il était neuf. Même logique pour un build: supprimer l'ancien artefact avant de reconstruire, sinon un build raté expédie le précédent.

- **Vérifier une modification sur le vrai résultat, pas sur l'intention.** Avoir écrit le code n'est pas l'avoir vu marcher. Recharger la page, relancer la commande, regarder la sortie.

- **Prouver qu'un test peut échouer.** Remettre le bogue une minute, voir le test rougir, puis le remettre en place. Un test qui passe toujours ne teste rien.

- **Une longue pause est l'endroit où le contexte se perd.** Si une session reprend après des heures, relire ce fichier et `AGENTS.md` avant d'agir, même si on les a déjà lus au début.

---

## Rencontrés sur ce projet

| Date | Ce qui s'est passé | Ce qu'on en retient |
|---|---|---|
| 2026-12-04 | Un dataset GitHub recommandé sans vérifier sa fraîcheur. Mort depuis juillet 2025, il contenait un set sur huit | Vérifier la date du dernier commit avant de bâtir sur un dépôt tiers |
| 2026-12-04 | Mes sources dataient d'avril 2026 et annonçaient le Set 6. Deux sets étaient sortis depuis | Pour une donnée qui bouge vite, vérifier à la source officielle, pas dans ce qu'un moteur de recherche renvoie |

<!-- Ajouter une ligne ici chaque fois qu'une erreur coûte du temps. Date, ce qui s'est passé, ce qu'on en retient. -->
