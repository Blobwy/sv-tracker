# Décisions

Journal des décisions d'architecture. Une entrée par décision, avec sa raison et ce qui a été écarté. Un agent IA qui lit ce fichier ne « corrige » pas un choix délibéré.

Format: numéro, date, décision, pourquoi, alternatives écartées. On ne supprime pas une entrée, on en ajoute une qui la remplace.

---

## ADR-001 — React/Vite pour le milestone 1, pas Python
**2026-12-04**

Le companion est une interface qu'on regarde pendant une partie: affichage temps réel, clics, images. Le navigateur est fait pour ça, et une app web se partage par un lien.

Écarté: Tkinter (laid, limité), PyQt (lourd, pénible à distribuer). Python revient au milestone 2 pour la vision par ordinateur, où tout l'écosystème est de son bord.

## ADR-002 — JavaScript, pas TypeScript, pour commencer
**2026-12-04**

Une nouveauté à la fois. React, la gestion d'état et un domaine de données inconnu sont déjà trois fronts. TypeScript sera ajouté quand le modèle de données se complexifiera, probablement au milestone 2 ou 3.

## ADR-003 — Source de données: portail officiel, DotGG en secours
**2026-12-04**

Le dataset `ParticleG/shadowverse-wb-db` a été écarté: quatre commits, dernier en juillet 2025, Set 1 seulement. Il manquait sept extensions.

Plan A: l'API interne du portail officiel `shadowverse-wb.com`, qui a les cartes le jour de la sortie en cinq langues. Non documentée, à découvrir via les DevTools.
Plan B: l'API publique DotGG, documentée mais fournie sans garantie de stabilité.

Dans les deux cas la couche de normalisation absorbe la différence, donc changer de source reste une modification locale.

## ADR-004 — Tickets en Markdown dans le dépôt, pas Jira ni GitHub Issues
**2026-12-04**

Les tickets vivent dans `tickets/`, un fichier par ticket. Raison: n'importe quel agent IA avec accès au système de fichiers peut les lire et les écrire à partir d'un simple chemin, sans authentification, sans réseau, sans API. Git fournit déjà l'historique.

Écarté: Jira (lourd, hors de proportion pour un projet solo), GitHub Issues (bon outil, mais demande réseau et authentification à chaque agent, et le contenu n'est pas lisible depuis le dépôt). GitHub Issues reste la voie de sortie si le projet devient collaboratif.

## ADR-005 — Docs en français, code et commits en anglais
**2026-12-04**

Les docs sont en français parce que c'est la langue de travail. Les identifiants de code, les noms de fichiers et les messages de commit sont en anglais: c'est la convention du métier, et le dépôt est destiné à être visible dans un portfolio.

## ADR-006 — AGENTS.md comme fichier de contexte canonique
**2026-12-04**

`AGENTS.md` est la source unique, `CLAUDE.md` ne fait que pointer dessus. AGENTS.md est le standard multi-outils (lu par Codex, Cursor, Copilot, Gemini CLI et d'autres), confié à l'Agentic AI Foundation sous la Linux Foundation en décembre 2025. Claude Code lit CLAUDE.md en priorité, d'où le fichier pointeur.

Écarté: maintenir le même contenu dans deux fichiers, qui divergent toujours.

## ADR-007 — Le système d'organisation reste petit, et grossit par incident
**2026-12-08**

Référence: le `SESSION_START.md` du projet Gestic, environ 870 lignes, qui encadre plusieurs agents IA sur une vraie infrastructure de production. Ce fichier est la bonne destination, pas le bon point de départ.

Chacune de ses règles vient d'un incident daté: une session qui a bâti sur un `main` périmé, une branche non mergée déployée deux fois en production, un agent réveillé après trente-cinq heures d'attente qui a mergé une PR rouge et lancé du SQL en production la nuit. Copier ces règles ici reviendrait à écrire des procédures pour des accidents qui ne peuvent pas arriver: il n'y a ni production, ni équipe, ni CI, ni base de données.

Décision: on garde les règles universelles (précédence, protection du fichier, permissions de lecture, une question à la fois, « fait » veut dire vérifié, finir le ticket, le fichier des pièges) et on laisse le reste arriver tout seul. `docs/PIEGES.md` est le fichier prévu pour grossir.

Garde-fou: si le temps passé à écrire du Markdown dépasse le temps passé à écrire du code, couper dans le processus, pas dans le code.

## ADR-008 — Python et application de bureau, remplace ADR-001 et ADR-002
**2026-12-08, décision de Gauthier**

ADR-001 (React) et ADR-002 (JavaScript plutôt que TypeScript) ne s'appliquent plus. Elles restent écrites plus haut: on ne supprime pas une décision, on explique pourquoi on en change.

Raisons:

1. **L'overlay.** La forme aboutie d'un deck tracker est une fenêtre sans bordure, semi-transparente, toujours au-dessus du jeu. Un navigateur ne peut pas faire ça, Qt le fait nativement. ADR-001 avait sous-estimé ce point.
2. **Le milestone 2 devient le même processus.** La capture par vision est en Python de toute façon. En restant en Python au milestone 1, il n'y a aucune API à écrire entre la capture et l'interface.
3. **Gauthier préfère Python**, et c'est un projet personnel qu'il faut avoir envie d'ouvrir le soir.

Ce qui avait été dit en faveur du web et qui reste vrai: un lien se partage mieux qu'un exécutable, et le milestone 3 sera du web de toute façon. Ces coûts sont acceptés.

Correction au passage: l'argument « il faudrait installer Python » était faux. PyInstaller et Nuitka empaquettent l'interpréteur dans l'exécutable. Les vrais coûts de distribution sont la taille du binaire (150 à 300 Mo avec PySide6 et OpenCV), les faux positifs antivirus sur un binaire non signé, et un build par système d'exploitation.

Ce qui ne change pas: la couche de données, les pièges connus, le découpage en milestones et tout le système d'organisation. Le travail de T-002 et T-004 aurait été identique dans les deux langages.

## ADR-009 — PySide6, pas PyQt6
**2026-12-08**

Les deux sont des liaisons Python vers Qt 6 avec une API presque identique. PySide6 est la liaison officielle du projet Qt, sous licence LGPL: une application peut être distribuée sans ouvrir son code et sans licence commerciale. PyQt6 est en GPL ou en licence commerciale payante, ce qui obligerait à ouvrir le code du projet ou à payer le jour où il est distribué.

Comme le projet vise une distribution publique, PySide6 évite un problème futur sans rien coûter aujourd'hui.

Conséquence pratique: dans la documentation trouvée en ligne, du code PyQt6 se traduit presque toujours en changeant l'import et en remplaçant `pyqtSignal` par `Signal`.
