ExoBot fournit quelques fonctions utiles facilitant le développement de Bots.

##str.isCommand()
Retourne si une chaîne de caractères est une commande ou non. Le préfixe de la commande est paramétrable dans le fichier [config.json](https://github.com/ewauq/exobot/blob/master/config.json) au paramètre `command_prefix`.

```javascript
var a = "/ping";
var b = "hello world";

a.isCommand() // Retourne true
b.isCommand() // Retourne false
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