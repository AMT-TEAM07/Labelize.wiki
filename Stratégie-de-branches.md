Nous avons choisi de protéger notre branche `main` car cette dernière sera utilisée par la suite pour le déploiement automatique. Afin d'amener nos fonctionnalités sur `main`, nous devons passer par des Pull Request.

**Important**
Nous ne pouvons pas protéger la branche main contre l'édition de fichier directement depuis Github. Il se peut donc que certains commit aient été fait directement depuis le main.


Nous avons ensuite la branche `dev`. Cette branche n'est pas protégée, mais nous essayons d'y faire très peu de commits directement. En effet, les rares commits sur cette branche seront des petits fix ne nécessitant pas la création d'une branche dédiée.