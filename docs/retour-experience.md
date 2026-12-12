# Retour d'expérience — Gestion collaborative avec Git

## Difficulté rencontrée

Lors de la mise en place du dépôt, la principale difficulté a consisté à découper la rédaction de la charte de collaboration en commits véritablement atomiques tout en veillant à ce que le graphe d'historique reflète clairement le cycle de vie de la branche de fonctionnalité jusqu'à sa fusion dans `main`. Une attention particulière a également été nécessaire pour éviter d'exposer des informations sensibles, comme mon adresse e-mail personnelle, dans les métadonnées Git et les captures d'écran.

## Méthode de résolution

Pour structurer l'historique, j'ai planifié le contenu du fichier `docs/charte-collaboration.md` en deux blocs logiques distincts avant de coder : d'abord les conventions de nommage et de commits, puis les règles de revue, de gestion des conflits et la _Definition of Done_. L'utilisation d'une branche dédiée `feature/charte-collaboration` et d'une fusion explicite a permis de conserver une trace lisible. Côté sécurité, j'ai vérifié ma configuration `user.email` et contrôlé chaque capture avant archivage.

## Pratique DevOps retenue

La pratique clé retenue est le **travail par branches courtes avec revue systématique et Definition of Done**. Combinée à des commits atomiques, cette discipline facilite la relecture par les pairs, limite les conflits d'intégration et garantit un historique auditable et fiable.
