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