ExoBot fournit quelques fonctions utiles facilitant le développement de Bots.

##str.isCommand()
Retourne si une chaîne de caractères est une commande ou non. Le préfixe de la commande est paramétrable dans le fichier [config.json](https://github.com/ewauq/exobot/blob/master/config.json) au paramètre `command_prefix`.

```javascript
var a = "/ping";
var b = "hello world";

a.isCommand() // Retourne true
b.isCommand() // Retourne false
```