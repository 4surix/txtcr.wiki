## Types : 

### Commentaire

- Exemples:
	- Vide: `////`
	- Non-vide: `//Puik crik//`
- Explication: Tout ce qu'il contient est ignorée.

### Nombre

- Exemples: `123`, `-34`, `7.987`, `-56.098`
- Explication: Nombre positif, négatif, entier, à virgule. Correspond aux types [int](https://docs.python.org/3/library/stdtypes.html#int) et [float](https://docs.python.org/3/library/stdtypes.html#float) en [Python](https://www.python.org/).

### Texte

- Exemple:
	- Vide: `""`
	- Non-vide: `"abricot"`
- Explication: Représente du texte. Correspond au type [str](https://docs.python.org/3/library/stdtypes.html#str) en [Python](https://www.python.org/).
- Échappement: Le caractère d'échappement correspond a `\`.
	- `\"`, permet de mettre le caractère `"` et d'éviter de refermer.
	- `\t`, permet de rajouter une tabulation.
	- `\n`, permet de rajouter un retour à la ligne.

### Texte simple

- Exemple:
	- Vide: `N'existe pas`
	- Non-vide: `poire`
- Explication: Représente du texte simple; sans espace, ni balise, ni échappement. Correspond au type [str](https://docs.python.org/3/library/stdtypes.html#str) en [Python](https://www.python.org/).

### Chaîne d'octet

- Exemple:
	- Vide: `''`
	- Non-vide: `'armoire'`
- Explication: Représente une chaîne d'octet. Correspond au type [bytes](https://docs.python.org/3/library/stdtypes.html#bytes) en [Python](https://www.python.org/).
- Échappement: Le caractère d'échappement correspond a `\`.
	- `\'`, permet de mettre le caractère `'` et d'éviter de refermer.
	- `\t`, permet de rajouter une tabulation.
	- `\n`, permet de rajouter un retour à la ligne.

### Booléen

- Exemple: `False` ou `True`
- Explication: Indique si cela est faux `False` ou vrai `True`. Correspond au type [bool](https://docs.python.org/3/library/stdtypes.html#boolean-values) en [Python](https://www.python.org/).

### None

- Exemple : `None`
- Explication: Indique une valeur null. Correspond au type [none](https://docs.python.org/3/library/stdtypes.html#the-null-object) en [Python](https://www.python.org/).

### Liste

- Exemple:
	- Vide: `[]`
	- Non-vide: `[123 'pouf']`
- Explication: Contient n'importe quel objet à la suite. Modifiable. Correspond au type [list](https://docs.python.org/3/library/stdtypes.html#list) en [Python](https://www.python.org/).

### Tuple

- Exemple:
	- Vide: `()`
	- Non-vide: `(456 'paf')`
- Explication: Contient n'importe quel objet à la suite. Non-modifiable. Correspond au type [tuple](https://docs.python.org/3/library/stdtypes.html#tuple) en [Python](https://www.python.org/).

### Dictionnaire

- Exemple:
	- Vide: `{}`
	- Non-vide: `{'pomme' 'poire'}`
- Explication: Permet d'associer un objet à une clé.  Correspond au type [dict](https://docs.python.org/3/library/stdtypes.html#dict) en [Python](https://www.python.org/).

### Classe

- Exemple:
	- Vide: `<>`
	- Non-vide: `<N#ZOUP I#{"puik" "pouik"}>`
- Explication: Représente une classe avec des paramètres (voir [Balises de catégorie](https://github.com/4surix/txtcr/wiki/Syntaxe#balises-de-cat%C3%A9gorie-)). Correspond approximativement au [class](https://docs.python.org/3/reference/compound_stmts.html#class) en [Python](https://www.python.org/).

## Balises de catégorie :

- `N#` Définie le nom de l'objet  
- `D#` Définie la description de l'objet  
- `R#` Revoit son contenue l'orque l'objet est seul
- `S#` Revoit son contenue l'orque l'objet est convertie en texte
- `T#` Définie une date/heure
- `C#` Définie la commande/le code de la requête
- `H#` Définie le hash (concernant principalement pour la sécurité)
- `I#` Balise pour les infos, toujours un [dictionnaire](https://github.com/4surix/txtcr/wiki/Syntaxe#dictionnaire)
- `L#` Définie la position et hash des valeurs bloquées.

## Fonctionnalités : 

### Clefs globales

Exemple : 
```
[
    :pomme
    :poire
    {
        verte // -> pomme = verte //
        jaune // -> poire = jaune //
    }
    {
        rouge // -> pomme = rouge //
        verte // -> poire = verte //
    }
]
```

### Valeurs bloquées

Exemple : 
```
{
    name Papatie
    img pppppppppp.png
    // On bloque le token avec @
        car c'est sensé être constant,
        contrairement au nom, l'image, ect...
    //
    token @ DFGYU7.6543Z.DCFU6
}
```

## Contextes : 

### Villes d'un pays
  
Nous avons 3 villes de France, pour chaqu'une nous avons son nom, ses coordonnées et son nombre d'habitant.  
Voici ce que cela donnerai :  
```
{"France" [
    {"nom" "Paris"
     "habitants" 2148000
     "coordonnées" (48.866667 2.333333) //Un tuple car les coordonnées ne change pas//
    }
    {"nom" "Montpellier"
     "habitants" 277639
     "coordonnées" (43.62505 3.862038)
    }
    {"nom" "Lille"
     "habitants" 232741
     "coordonnées" (50.633333 3.066667)
    }
 ]
}
```

### Poste d'un message
  
Imaginons qu'on a un serveur de messagerie et qu'on poste un message d'un utilisateur.  
Le serveur a besoin de :
- L'ID de l'utilisateur, `uid`
- Du contenue du message, `message` 
- de l'ID du salon où l'on poste le message, `salon` 
- Si il y un fichier avec le message, `fichier`
  
Cela ressemblerai à ça :
```
<N#MESSAGE
 C#POST
 I#{"uid" 876793
    "salon" 1234567890
    "message" "Piou piou piou."
    "fichier" None
 }
>
```
  
Puis, le serveur renvoie une réponse indiquant que le message a bien été posté et son ID:
Cela ressemblerai à ça :
```
<N#MESSAGE
 C#200
 I#{"id" 6543}
>
```