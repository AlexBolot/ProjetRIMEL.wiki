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

- Est-ce que les langages/technologies ont un impacte sur l'utilisation des paramètres de haut niveau ?
  - Y a t-il des paramètres spécifiques à certain langages/technologie ?
  - nombre de paramètre
  - nature du paramètre (dans la commande d'éxécution, un fichier bash, un docker-compose, un dockerfile...)

Méthodologie: 
### 1er étape
- Dans un premier temps nous allons effectué une recherche manuellement afin de déterminer un petit ensemble de projet intéressant a étudier (~ 2 ou 3). Nous avons décidé de nous concentrer sur une technologie afin de pouvoir en déterminer les pratiques pour celle-ci. 

- Ensuite nous allons effectuer une analyse statistique pour déterminer les paramètres utilisés dans les DockerFiles/Docker-compose, comment sont utilisés les volumes, voir les variable d'environement utilisé à la compilation ou à l’exécution et enfin observer les variables qui sont modifiés dans la commande d’exécution.

- Grâce aux informations que nous avons récupéré précédemment nous allons développer un algorithme (script ou programme) capable obtenir automatiquement ses informations sur n'importe quelle autres projets de la même technologie.

### 2ème étape
- Dans un deuxième temps nous allons refaire la première étape en utilisant des projets développer dans une autre technologie afin de pouvoir effectuer une comparaison.

### 3ème étape
- Et enfin nous voulons automatiser cela sur un ensemble de projet. Pour cela nous allons utiliser un crawler pour récupérer un ensemble de répository sur github comportant un DockerFile et utilisant les technologies que nous avons analyser.
    - Afin d'obtenir des résultats intéressant à étudier nous pouvons filtrer les répo pour ne garder que ceux qui ont le plus grand nombre d'étoiles
    - nous pouvons aussi regarder l'API graphql de github pour récupérer l'URL des répos qui nous interessent

Article:
Nous allons principalement nous aider de la documentation de docker. Celle-ci nous permettra d'analyser de toutes les possibiltés de configuration dans des dockerfiles ou des docker-composes. 

https://docs.docker.com/engine/reference/run/

https://docs.docker.com/compose/compose-file/ 

