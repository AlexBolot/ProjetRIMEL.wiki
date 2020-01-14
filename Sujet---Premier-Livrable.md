# I - Notre équipe

- Alexandre Bolot
- Théos Mariani
- Corentin Artaud
- Elena Morón Vidal

# II - Thème et problématique générale

### Comment les paramètres de haut niveau agissent sur des logiciels conteneurisés ?

De plus en plus de systèmes actuels utilisent des logiciels conteneurisés. Il s'agit principalement de conteneurs Docker, qu'il est possible de paramétriser pour en faire varier le comportement (à la création ou à l'execution).

Or, il existe de nombreux moyens de paramétriser des conteneurs Docker, et cela crée une forte hétérogénéité entre les différents projets.

C'est en cela que ce sujet nous intéresse : cette hétérogénéité rend plus complexe la maintenabilité des projets et il pourrait être utile d'étudier les tendances actuelles pour (peut-être) en déduire une norme.

Notre objectif ici n'est pas de chercher la meilleur façon de faire, mais la ou les pratiques les plus répandues.

# II - Sous questions, métriques, KPI et outils

Nous souhaitons nous centrer sur une zone plus précise de la problématique générale : **Quelles parties du projet ou de son cylce de vie sont impactées par ces configurations ?**

Plus précisément nous avons choisi de nous orienter sur les sous-questions suivantes :

- Quelles sont les différentes possibilités en paramètre de haut niveau et les quel sont le plus utilisé ?
Le but ici va être de déterminer des catégories de paramètre
- Quelles sont les différentes techniques pour passer les paramètres de haut de niveau et qu'elles sont les impactes sur le déploiement ?
- Est-ce que les langages/technologie ont un impacte sur l'utilisation des paramètres de haut niveau ?
  - Y a t-il des paramètres spécifiques à certain langages/technologie ?
  - nombre de paramètre
  - nature du paramètre (dans la commande d'éxécution, un fichier bash, un docker-compose, un dockerfile...)

Méthodologie: 
- Utiliser un crawler pour récupérer un ensemble conséquent de répo sur github comportant un DockerFile et étant écris dans un des langage recherchés
    - Afin d'obtenir des résultats interessant à étudier nous pouvons filtrer les répo pour ne garder que ceux qui ont le plus grand nombre d'étoiles
    - nous pouvons aussi regarder l'API graphql de github pour récupérer l'URL des répos qui nous interessent
- Une fois les répos obtenu, utiliser un algorithm (script ou programme) afin d'obtenir des informations plus précises sur la façon dont le DockerFile est écrits (Multi-stage/single-stage) et voir les différents paramêtre globaux définis (port-exposé, Variable d'environement définis, volumes) puis voir la méthode d'instanciation du conteneur (shell script, docker-compose) et observer les variables modifiés lors de l'instanciation
- En plus, avec un parser nous pouvons obtenir les variables de haut niveau des Dockerfile les plus utilisées et réaliser des statistiques qui nous aident à mieux comprendre l'impact qu'elles ont dans les projets.
- avec ces données nous devrions pouvoir être en mesure de comprendre comment le projet est impacté par les variables de haut niveau.
    
Article:
Nous allons principalement nous aider de la documentation de docker. Celle-ci nous permettra d'analyser de toutes les possibiltés de configuration dans des dockerfiles ou des docker-composes. 

https://docs.docker.com/engine/reference/run/

https://docs.docker.com/compose/compose-file/ 

