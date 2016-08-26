ExoBot est fourni avec deux commandes basiques ainsi qu'un exemple. Vous pouvez vous en inspirer afin de créer vos propres commandes.

## Fonctionnement des commandes

Une commande est constituée d'un fichier `.js` placé dans un répertoire du même nom, le tout placé dans le répertoire `commands`.

Par exemple, si je souhaite ajouter la commande `help`, j'aurais : 
```
exobot
   | commands
      | avatar
      | example
      | help
         | help.js
      | ping    
   | libs
    config.json
    run.js
```