# Generics
Dans chaque fichier Dockerfile il peut y avoir 1 ou plusieurs images intermédiaires servant à la compilation du programme hébergé et une (la dernière servant à définir l'environement d'exécution)

# NodeJS
Dans les projets NodeJs nous allons toujours retrouver un fichier package.json qui contiendra toutes les dépendances vers les bibliothèques de npm. De plus il contiendra obligatoirement le nom du package et la version du projet.
### Dockerfile
Normalement, dans le Dockerfile nous allons voir le port que nous allons exposer au daemon et, parfois, nous pourrions avoir aussi l'utilisateur 'node' qui permet lancer le conteneur comme un utilisateur sans privileges.

### Ligne de commande
Il faudra indiquer le port et le nom du conteneur. En plus, pour établir les variables d'environnement il faudra mettre l'option "-e NODE_ENV=production".

+ [Dockerizing a NodeJS web app](https://nodejs.org/de/docs/guides/nodejs-docker-webapp/)
+ [Des bonnes pratiques](https://github.com/nodejs/docker-node/blob/master/docs/BestPractices.md)

# GO
### Dockerfile
Nous avons triés les variables d'environnements d'un projet GO en deux grandes catégories :
* pendant la compilation 
Toutes les variables qui sont entre le premier et le dernier FROM du dockerfile.
* pendant l'exécution
Toutes les variables qui sont après le dernier FROM du dockerfile.

* ENV Variable pour le système
Elles sont utilisées par l'application en GO (Variable GO, secret , key)
* ARG Variable pour docker
permet aux développeur qui va compiler l'image de passer des paramètres dans ligne de commande. (exemple proxy, version...)

### Ligne de commande
* port (Paramètre réseau)
* Paramètre de stockage (minio)