### **Introduction**
Le présent travail consiste à mettre en oeuvre une intégration continue (CI) en utilisant un service web d'hébergement et de gestion de développement de logiciels **(GITHUB)**, un système d'intégration continue **(TARVIS-CI)** et un système de déploiement **(HEROKU)**. cette intégration continue sera appliquée sur une partie d'un projet Maven conçu et développé auparavant en langage Java, pour la création des enveloppes à partir d'un nuage de points, la partie sélectionnée pour ce travail consiste à la création de l'enveloppe Bounding Box pour un nuage de points.

### **Démarche:**
L'intégration continue objet de ce travail, sera une pipeline qui assure les principales étapes : compiler--> Tester --> Package --> Vérifier --> déployer, les premiers étapes sont assurés par le Travis-CI, alors que le dernier étape est assuré par le Heroku.

### GitHub
***
* Pousser le projet dans github.
* Création d'un fichier .travis.yml dans la racine de mon projet, qui sera utilisé comme un fichier de configuration par Travis-ci.
### Tarvis-ci
***
* Dans le site https://travis-ci.org/ connecter avec le compte Github, Travis-ci affiche la liste des répertoires liés à mon répertoire personnel GitHub,
* sélectionner (Activer) le répertoire correspond a mon projet, et dans la partie de configuration activer les option _Build Pushed Braches_ et _Build Pushed Pull Requests_
* dans le fichier .travis.yml ajouter la configuration nécessaire à savoir le langage pour la compilation, la version, les scriptes a exécuter, les différents condition, les branches utilisé ...etc.

language: java
script:
 - mvn compile
 - mvn test
 - mvn package
 - mvn verify

branches:
  only:
    - master


### Heroku 
***
* Dans le site https://www.heroku.com/, créer une nouvelle application.
* Huroku offre trois méthodes de déploiement _HerokuGit, GitHub , Dropbox_, dans ce cas j'ai utilisé _GitHub _.
* Huroku offre la possibilité d'un déploiement automatique, j'ai opté pour un déploiement automatique.
* Il propose aussi l'option _"Wait for CI to passe befor deply"_, cette option oblige Huroku de ne pas procéder au déploiement jusqu'a ce que Tarvis-ci termine avec succées les différents étapes _"Build, Test, Package, Verify"_.
![Image Pipline](https://github.com/salim78/test1/blob/master/image/aa1.bmp)
   ### Pipeline Continuous Intergation

 
 
    
   

