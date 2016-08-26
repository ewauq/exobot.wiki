Exobot est fourni avec deux commandes basiques ainsi qu'un exemple. Vous pouvez vous en inspirer afin de créer vos propres commandes.

## Fonctionnement des commandes

Une commande est constituée d'un fichier `.js` placé dans un répertoire du même nom, le tout placé dans le répertoire `commands`. Tout ce qui concerne une commande se trouve exclusivement dans ce répertoire.

Lorsqu'un commande est envoyée par un utilisateur, le répertoire `commands` est entièrement scanné, à la recherche de la commande dont un des *triggers* correspond avec la commande envoyée par l'utilisateur.

La commande *[example](https://github.com/ewauq/exobot/blob/master/commands/example/example.js)* est documentée et prête à être modifiée pour la création d'une nouvelle commande.



## Ajouter une commande

Prenons comme exemple l'ajout d'une commande `help`.

#### Etape 1 : Créer le répertoire et son fichier .js

Dupliquez simplement le répertoire `example` ainsi que son script. Prenez soin de bien modifier les noms `example` avec le nom de votre nouvelle commande (`help` pour l'exemple).

#### Etape 2 : Modifier les triggers

Les triggers sont les mots qui vont permettre le déclenchement de la commande. Vous pouvez en ajouter autant que vous le souhaitez. **Un trigger doit être unique. Il ne doit pas être utilisé pour une autre commande.**

Vous pouvez ajouter plusieurs orthographes possibles, cela facilitera l'utilisation de la commande.

```javascript

var triggers = [
    "help",
    "infos",
    "info"
]
```

** Attention : les triggers doivent impérativement être exportés si vous voulez que le bot puisse faire la correspondance !** Cela permet de récupérer les triggers depuis un autre fichier `.js`. 

```javascript
exports.triggers = triggers;
```

Si vous avez d'autres données à exporter du fichier commande, utilisez `exports`.

#### Etape 3 : Modifier les réponses

Notre commande exemple `help` n'a besoin que d'une seule réponse : le message d'aide.

La réponse peut être une phrase simple, une expression ou une phrase littérale (voir [[Formats de réponses]]).

```javascript
var responses = [
    "Bonjour, je suis un bot ! Voici les commandes disponible : ..."
]
```

#### Etape 4 : Le script de la commande

N'oubliez pas de modifier le nom de la commande : 

```javascript
this.name = "example";
// en
this.name = "help";
```

Là, pas de miracle c'est à vous d'y ajouter votre propre code. Tout se passe dans le bloc `try{}`.

Pour notre exemple avec la commande `help`, le code serait le suivant : 

```javascript
try {
    this.output = responses[0]; 
    // Retourne la seule réponse.
}
```

ou si vous avez prévu plusieurs réponses possibles dans `responses` : 

```javascript
try {
    var func = require('../../libs/functions.js');

    this.output = func.randomize(responses); 
}
```

## Supprimer une commande

Pour supprimer une commande, c'est très simple, il suffit de supprimer son répertoire avec son script `.js`.