Nous avons choisi de protéger notre branche `main` car cette dernière sera utilisée par la suite pour le déploiement automatique. Afin d'amener nos fonctionnalités sur `main`, nous devons passer par des Pull Request depuis la branche `dev`.

Il est important de noter que nous ne pouvons pas protéger la branche `main` contre l'édition de fichier depuis Github. Il se peut donc que certains commit aient été fait directement depuis le `main`.


Nous avons ensuite la branche `dev`. Cette branche n'est pas protégée et c'est la que nous faisons tous nos commits. 

Nous avons plusieurs projets dans le même repo. Par conséquent, chaque développeur travaille sur un projet séparé et nous avons donc que très rarement des conflits. Nous avons donc choisi cette stratégie de branche pour sa simplicité.

Lorsqu'un certain nombre de features ont été implémentées dans `dev` et que la branche `dev` est stable, nous faisons une Pull Request pour la branche `main` et lui apportons les dernières fonctionnalités.