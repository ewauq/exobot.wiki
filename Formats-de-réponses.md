Il est possible de former des phrases réponses de trois façons différentes.

## Phrases simples

Comme son nom l'indique, c'est une phrase toute simple.

```javascript
var reponses = [
    "Bonjour, je me prénomme Jean, j'ai 25 ans.",
    "Salut, je suis Jean et j'ai 25 ans.",
    "Hello, moi c'est Jean."
];

func.randomize(reponses); // Retourne une des trois phrases de "reponses".
```

## Phrases littérales

Ces phrases contiennent des littéraux (`${variable}`) qui seront remplacées par la valeur des attributs d'un objet passé en paramètre dans la fonction `template()`.

```javascript
var reponses = [
    "Bonjour, je me prénomme ${nom}, j'ai ${age} ans.",
    "Salut, je suis ${nom} et j'ai ${age} ans.",
    "Hello, moi c'est ${nom}."
];

var personne = {
    nom: "Jean"
    age: "25"
};

func.randomize(reponses).template(personne); 
// Retourne une des trois phrases en remplaçant les littéraux :
// "Bonjour, je me prénomme Jean, j'ai 25 ans." OU
// "Salut, je suis Jean et j'ai 25 ans." OU
// "Hello, moi c'est Jean."
```

## Phrases expressions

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