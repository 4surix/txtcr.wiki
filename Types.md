**dict**

- Balise : `{}`  
- Exemple : `{"poire" "pomme"}`  
- Explication :  
Les dict permet d'associer une valeur (de tout et n'importe quel type) à une clé (de type str, pos, neg, tuple). La clé permet de récupérer la valeur.  

**list**  

- Balise : `[]`  
- Exemple : `["pouet" +12]`  
- Explication :  
Les list permettent de contenir des objets à la suite, pour récupérer un objet il faut sa position, attention on commence par 0 !  

**tuple**  

- Balise : `()`  
- Exemple : `(-14 "buisson")`  
- Explication :  
C'est pareil que les list, sauf qu'un tuple ne peut pas être modifier !  

**str**

- Balise : `"`  
- Exemple : `"Pomme de terre"`  
- Explication :  
Les str c'est du texte tout simplement, on peut mettre tout est n'importe quoi dedans, sauf 2 exceptions :  
    - `"` : Et oui, si vous remettez la balise dedans, cela va fermer le str, du coup il faut utiliser `\` juste avant pour l'ignorer  
    - `:` : Comme pour l'autre symbole, utilisez `\` pour l'ignorer, mais c'est seulement nécessaire si le texte est dans une condition  
Vous pouvez aussi utiliser les retours à la ligne `\n` et les tabulations `\t`  
Les redirections ne sont utilisable que si vous mettez `r` juste avant le str, exemple : `r"pouf #paf#"`  
Les str avec redirection peuvent être utilisés sans être appelés, si vous les appelez vous pouvez passez en paramètre des valeurs
  
**bytes**  

- Balise : `'`  
- Exemple : `'Armoire'`  
- Explication :  
Il n'y a pas vraiment de particularité (pour le moment en tout cas) avec ce type, c'est, en résumé, comme le type str, sauf qu'on le manipule avec des nombres

**pos**  

- Balise : `+`  
- Exemple : `+123`  
- Explication :  
Ce sont les nombres positifs, il peuvent s'additionner, se soustraire, être entier ou décimal, bref ce sont des nombres  

**neg**

- Balise : `-`  
- Exemple : `-456`  
- Explication :  
Pareil que les pos mais cela concerne les nombres négatifs

**bool**

- Balise : `1` et `0`
- Exemple : `1"C'est vrai"`
- Explication :  
Les bool indique si c'est vrai `1` ou faux `0`, et possède un commentaire personnalisable qui est comme un str  

**none**  

- Balise : `O`
- Exemple : `O"C'est vide"`
- Explication :  
Les none c'est... rien, qu'on renvoie par exemple dans une condition si on ne veux rien renvoyer, ils possède aussi un commentaire personnalisable qui est comme un str  

**calc**  

- Balise : `=`  
- Exemple : `=3*(10+2)`  
- Explication :  
C'est le façons de faire des calculs, les redirections peuvent être utilisée, exemple : `=6*#nbr_oiseaux#+2`  
Ils peuvent être utilisés sans être appelés, si vous les appelez vous pouvez passez en paramètre des valeurs, utile si vous avez mit des redirections

**cond**  

- Balise : `:`  
- Exemple : `: "a" inn "arbre" :`  
- Explication :  
Les conditions sont composées de comparaisons et/ou d'actions, elles sont obligatoirement appelable

**result**  

- Balise : `Aucune`  
- Exemple : `((+1 +4 +5), "pomme")`  
- Explication :  
Les result sont un type un peu spécial, on ne peut pas en créer, et on l'obtient si il y a plusieurs renvoie dans une  condition 