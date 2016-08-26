ExoBot fournit quelques fonctions utiles facilitant le développement de Bots.

N'oubliez pas d'appeler la librairie de fonctions :

```javascript
var func = require('../../libs/functions.js');
```

##str.isCommand()
Retourne si une chaîne de caractères est une commande ou non. Le préfixe de la commande est paramétrable dans le fichier [config.json](https://github.com/ewauq/exobot/blob/master/config.json) à l'attribut `command_prefix`.

```javascript
var a = "/ping";
var b = "hello world";

a.isCommand(); // Retourne true
b.isCommand(); // Retourne false
```

##str.in()
Vérifie si la chaîne de caractères est présente ou non dans l'objet. La vérification est sensible à la casse.

```javascript
var obj = [
    "hello",
    "world"
];

var a = "Hello";
var b = "hello";
var c = "world!";

a.in(obj); // Retourne false
b.in(obj); // Retourne true
c.in(obj); // Retourne false
```

##str.template()

Retourne la chaîne de caractères après avoir cherché et remplacé les littéraux par la valeur des attributs de l'objet passé en paramètre.

Les noms des attributs doivent être les mêmes que les noms des littéraux à remplacer. Si un littéral n'est pas trouvé, il est laissé tel quel dans la phrase (voir `phrase_b`).

```javascript
var obj = {
    name: "Jean",
    age: "25"
};

var phrase_a = "Bonjour, je m'appelle ${name}, j'ai ${age} ans.";
var phrase_b = "Bonjour, je m'appelle ${name}, j'ai ${age} ans et je suis un ${gender}.";

phrase_a.template(obj); 
// Retourne "Bonjour, je m'appelle Jean, j'ai 25 ans."

phrase_b.template(obj); 
// Retourne "Bonjour, je m'appelle Jean, j'ai 25 ans et je suis un ${gender}." 
// Le littéral n'est pas remplacé.
```

##randomize()

Obtient aléatoirement l'élément d'un objet. L'élément peut contenir une expression commençant par # (voir *Phrases expressions*).

Voir également : [[Formats de réponses]].

#### Phrases simples

```javascript
var reponses = [
    "Hello, je suis un bot !",
    "Salut, moi je suis un bot !",
    "Je suis un bot, bonjour."
];

func.randomize(reponses); // Retourne une des trois phrase de l'objet "reponses".
```

#### Phrases expressions

La phrase expression doit être au format `#(element1|element2...)` et **sans espace**.

```javascript
var reponses = [
    "#(Salut|Bonjour|Hello|Hey)( !|.)",
    "#(Au revoir|Salut)( et bonne nuit| fais de beaux rêves| dort bien)(.| !)",
    "#(Bonne nuit.|Au revoir.|Salut !|Bye bye.)"
];

func.randomize(reponses); 
// Retourne une des trois phrase de l'objet "reponses", tout 
// en mélangeant les groupes de mots.
```

L'expression `#(Salut|Bonjour|Hello|Hey)( !|.)` retournera une phrase constituée aléatoirement :

```
Salut.
Salut !
Bonjour.
Bonjour !
Hello.
Hello !
Hey.
Hey !
```

L'expression `#(Au revoir|Salut)( et bonne nuit|, fais de beaux rêves|, dors bien)(.| !)` retournera :

```
Au revoir, fais de beaux rêves.
Au revoir et bonne nuit !
Salut, dors bien.
etc...
```