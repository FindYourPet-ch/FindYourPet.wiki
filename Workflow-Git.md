# Workflow git 

Cette page synthétise le git workflow dont s'inspire notre dépôt. Pour plus de précision, consulter la [page officielle](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

![Schéma gitflow](https://github.com/Quillasp/AMT-Semester-Project/blob/main/graphics/gitflow.png)

### Branche main
La branche _main_ répertorie l'historique des releases du projet. Les commits sont généralement marqué par un tag avec un numéro de version.
> Le nom des commits sur main correspond au numéro de version publié. Par exemple: v0_0 (pour v0.0), v0_1 (pour v0.1)

### Branche develop
La branche _develop_ sert de branche d'intégration aux différentes fonctionnalités (_features_) du projet.

### Branche feature
Chaque nouvelle fonctionnalité fait l'objet d'une branche _feature_. Les branches _feature_ sont toujours issues de la branche _develop_. Lorsque une fonctionnalité est implémentée, la branche sous-jacente est fusionnée avec la branche _develop_
> Le nom des branches features est préfixé par 'ft'. Par exemple, ft_db_connection, ft_home_page

### Branche release
Lorsque le projet doit faire l'objet d'une _release_, la branche _release_ est créée à partir de la branche _develop_. À ce moment, aucune nouvelle fonctionnalité ne doit être ajoutée. Seul de la correction de bug, de la documentation et des tâches liées à la _release_ vont dans cette branche. Lorsque la _release_ est prête, la branche est fusionnée avec le _main_  et la branche _develop_.
> Le nom des branches release est préfixé par 're' suivi du sprint. Par exemple, re_sprint000, re_sprint001

### Branche hotfix
Ce type de branche sert au patch rapide d'une _release_ en production. Elle est basée sur le _main_ et non sur _develop_. Lorsque le correctif est terminé, la branche est fusionnée avec le _main_ et _develop_ (ou la branche de _release_ courante). La branche _main_ est mise à jour avec un nouveau numéro de version.
> Le nom des branches hotfix est préfixé par 'hot' suivit du numéro de la version corrigée. Par exemple: hot_v0_0 (v0.0), hot_v0_1) (v0.1)

