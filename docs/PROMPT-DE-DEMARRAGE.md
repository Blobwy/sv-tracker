# Prompt de démarrage

À copier-coller au début d'une conversation avec n'importe quel assistant IA qui a accès au dossier du projet. C'est ce qui remplace les captures d'écran et les réexplications.

---

```
Projet: sv-tracker, chemin: <CHEMIN DU DOSSIER>

Avant de répondre, lis dans cet ordre:
1. AGENTS.md
2. docs/ARCHITECTURE.md
3. docs/DECISIONS.md
4. les fichiers de tickets/ dont le status est doing ou blocked
5. la dernière entrée de JOURNAL.md

Puis dis-moi en trois lignes où en est le projet selon toi, et ce que tu
comprends de la prochaine étape. Ne commence pas à coder avant que je
confirme.

Ma demande: <TA DEMANDE>
```

---

## Pourquoi le « ne commence pas avant que je confirme »

Ça coûte un aller-retour et ça évite le pire scénario: un assistant qui a mal lu l'état du projet et qui part écrire du code sur une base fausse pendant vingt minutes. Le résumé en trois lignes sert de vérification: s'il est faux, on le corrige tout de suite.

## Pour un assistant sans accès au système de fichiers

Si l'outil utilisé ne peut pas lire le dossier, coller le contenu de `AGENTS.md`, `docs/ARCHITECTURE.md` et le ou les tickets concernés. C'est trois copier-coller au lieu d'une pile de captures d'écran, et c'est toujours à jour.

## Fin de session

Avant de fermer la conversation:

```
On arrête ici. Mets à jour le status des tickets touchés, ajoute une
entrée dans JOURNAL.md avec ce qu'on a fait, ce qui bloque et la
prochaine étape, et si on a pris une décision d'architecture,
ajoute-la à docs/DECISIONS.md.
```

C'est l'étape que tout le monde oublie et c'est celle qui fait fonctionner le système. Un dépôt dont le journal n'est pas à jour redevient un dépôt où il faut tout réexpliquer.
