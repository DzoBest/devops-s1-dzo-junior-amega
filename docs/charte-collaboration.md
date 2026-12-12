# Charte de collaboration Git & DevOps

Ce document définit les règles communes de gestion de code et de validation pour garantir la qualité et la traçabilité du projet.

## 1. Convention de nommage des branches

Toute modification doit être développée dans une branche dédiée créée depuis `main` :

- `feature/<nom-court>` : ajout d'une nouvelle fonctionnalité ou documentation (ex. `feature/charte-collaboration`).
- `fix/<nom-court>` : correction d'un bug ou d'une anomalie (ex. `fix/erreur-lien-readme`).
- `docs/<nom-court>` : mise à jour uniquement documentaire.
- `chore/<nom-court>` : tâche technique, configuration ou maintenance.

## 2. Règles de commits

Les commits doivent être **atomiques** (une seule intention logique par commit) et suivre le format **Conventional Commits** :

- `feat: <description>` : ajout fonctionnel
- `fix: <description>` : correction
- `docs: <description>` : documentation
- `chore: <description>` : maintenance / outillage

Chaque message est rédigé à l'impératif, de manière concise et explicite.

## 3. Critères de revue de code (Pull Request)

Avant toute fusion dans `main`, la branche doit être relue selon les critères suivants :

- **Conformité :** le changement répond exactement au besoin attendu sans ajout superflu.
- **Lisibilité :** le code ou la documentation est clair, structuré et sans fautes majeures.
- **Sécurité :** aucun mot de passe, token, clé API ou donnée personnelle sensible n'est présent.
- **Historique propre :** les commits sont atomiques et compréhensibles.

## 4. Traitement des conflits

En cas de conflit lors d'une mise à jour ou d'une fusion :

1. Récupérer l'état à jour de `main` : `git fetch origin && git rebase origin/main` (ou `git merge origin/main`).
2. Ouvrir les fichiers en conflit, analyser les blocs `<<<<<<<`, `=======`, `>>>>>>>` et conserver la version cohérente.
3. Tester et vérifier le résultat avant de finaliser (`git add` puis `git rebase --continue` ou `git commit`).

## 5. Definition of Done (DoD)

Une tâche est considérée comme **terminée (`Done`)** uniquement lorsque :

- [ ] Tous les critères fonctionnels et documentaires sont remplis.
- [ ] Les commits sont atomiques et respectent la convention de nommage.
- [ ] La branche a été poussée sur le dépôt distant et relue (PR ou `git diff`).
- [ ] La fusion dans `main` est effectuée sans conflit et vérifiée via un clone propre.
