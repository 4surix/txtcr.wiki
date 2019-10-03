Voici les types que l'on peut retrouver dans le langage.  
Presque tout les types on une balise ouvrante et parfois aussi une balise fermante.  

## str

- Balise ouvrante : `"`  
- Balise fermante : `"`  
- Exemple : `"Pomme de terre"`  
- Explication :  
Les str c'est du texte tout simplement, on peut mettre tout est n'importe quoi dedans, sauf 1 exceptions :  
    - `"` : Et oui, si vous remettez la balise dedans, cela va fermer le str, du coup il faut utiliser `\` juste avant pour l'ignorer  
Vous pouvez aussi utiliser les retours à la ligne `\n` et les tabulations `\t`.  
- Code : 
```lua
{
    "pouet" "pomme #'paf'#"
}

pouet
```  
Résultat : `"pomme #'paf'#"`

## rstr

- Balise ouvrante : `r"`  
- Balise fermante : `"`  
- Exemple : `r"Pomme de terre"`  
- Explication :  
C'est un str mais avec les redirections activées.  
`Pomme #poire# !` dans un str les `#` sont considérés comme de simple caractère, mais dans un str avec redirection activé le langage va chercher ce qui il a entre les `#` donc ici `poire`.  
Les str avec redirection peuvent être utilisés sans être appelés, si vous les appelez vous pouvez passer en paramètre des valeurs.  
- Code : 
```lua
{
    "pouet" r"pomme #'paf'#"
}

"pouet"({"paf" "haricot"})
```  
Résultat : `"pomme haricot"`
  
## bytes

- Balise ouvrante : `'`  
- Balise fermante : `'`  
- Exemple : `'Armoire'`  
- Explication :  
Il n'y a pas vraiment de particularité (pour le moment en tout cas) avec ce type, c'est, en résumé, comme le type str, sauf qu'on le manipule avec des nombres.  
On peut l'utiliser aussi pour les redirections dans un str, cela évite de mettre des `\`, exemple : `"poire #\"pomme\"# fraise"` = `"poire #'pomme'# fraise`
- Code : 
```lua
{
    "pouet" 'arbre'
}

##"pouet"#| +0#|
```  
Résultat : `+97`

## pos

- Balise ouvrante : `+`  
- Balise fermante : `Aucune`  
- Exemple : `+123`  
- Explication :  
Ce sont les nombres positifs, ils peuvent s'additionner, se soustraire, être entiers ou décimaux, bref ce sont des nombres  
- Code : 
```lua
{
    "pouet" +12
}

=pouet+10;
```  
Résultat : `+22`

## neg

- Balise ouvrante : `-` 
- Balise fermante : `Aucune`  
- Exemple : `-456`  
- Explication :  
Pareil que les pos mais cela concerne les nombres négatifs
- Code : 
```lua
{
    "pouet" -16.5
}

=(pouet - 5.5);
```  
Résultat : `-22`

## nbr

- Balise : `Aucune`  
- Exemple : `65`  
- Explication :  
C'est un nombre, mais qui n'a pas de signe, il est ni positif, ni négatif, et il ne peut pas être modifier, c'est utile dans certaine situation (fin je crois). Vous pouvez toujours convertir le nbr en pos ou neg ou même en str suivant votre utilisation.
- Code : 
```lua
{
    "pouet" : acts
        set nbr 10
        ~cvt (pos nbr)
    :|
}

=pouet()-3;
```  
Résultat : `+7`

## bool

- Balise ouvrante : `1"` ou `0"`
- Balise fermante : `"` 
- Exemple : `1"C'est vrai"`
- Explication :  
Les bool indiquent si c'est vrai `1` ou faux `0`, et possède un commentaire personnalisable qui est comme un str  
- Code : 
```lua
{
    "pouet" 1"C'est vrai"
}

: pouet == 1"Oui" :|
```  
Résultat : `1""`
## none  

- Balise ouvrante : `O"`
- Balise fermante : `"` 
- Exemple : `O"C'est vide"`
- Explication :  
Les none c'est... rien, qu'on renvoie par exemple dans une condition si on ne veut rien renvoyer, ils possèdent aussi un commentaire personnalisable qui est comme un str  
- Code : 
```lua
{
    "pouet" O"Il n'y a un aucun"
}

: pouet == O"Nul" :|
```  
Résultat : `1""`

## calc

- Balise ouvrante : `=`  
- Balise fermante : `;` 
- Exemple : `=3*(10+2)`  
- Explication :  
C'est la façon de faire des calculs, les redirections peuvent être utilisées, exemple : `=6*#nbr_oiseaux#+2`  
Ils peuvent être utilisées sans être appelés, si vous les appelez vous pouvez passer en paramètre des valeurs, utile si vous avez mis des redirections
- Code : 
```lua
{
    "pouet" =nbr+10;
}

pouet({"nbr" +5})
```  
Résultat : `+15`

## cond

- Balise ouvrante : `:`  
- Balise fermante : `:|` 
- Exemple : `: "a" inn "arbre" :|`  
- Explication :  
Les conditions sont composées de comparaisons et/ou d'actions, elles sont obligatoirement appelable
- Code : 
```lua
{
    "lettre" "a"
    "pouet" : lettre inn mot
         then
             get r"#'lettre'# est dans #'mot'# !"
         else
             get r"#'lettre'# n'est pas dans #'mot'# !"
    :|
}

"pouet"({"mot" "arbre"})
```  
Résultat : `"a est dans arbre !"`

## result

- Balise : `Aucune`  
- Exemple : `((+1 +4 +5), "pomme")`  
- Explication :  
Les result sont un type un peu spécial, on ne peut pas en créer, et on l'obtient si il y a plusieurs renvoie dans une  condition. C'est une sorte de mélange d'un tuple et d'un dict, le tuple contient les valeurs dans leur ordre d'envoie, et le dictionnaire contient les valeurs en fonction de l'action qui les a envoyée.  
- Code : 
```lua
{
    "pomme" "rouge"
    "pouet" : acts
        ~ale (+0 +10) (+4 +13)
        get pomme
    :
}

pouet()
#pouet() "ale"#|
#pouet() "ale" +1#|
```  
Résultats :  
`((+4 +12), "rouge")`  
`(+4 +12)`  
`+12`  

## tuple

- Balise ouvrante : `(`
- Balise fermante : `)`  
- Exemple : `(-14 "buisson")`  
- Explication :  
C'est pareil que les list, sauf qu'un tuple ne peut pas être modifié !  
- En prog : 
```lua
{
    "pouet" (
        "pomme" "poire"
    )
}

#pouet +1#|
```  
Résultat : `"poire"`

## list  

- Balise ouvrante : `[`
- Balise fermante : `]`   
- Exemple : `["pouet" +12]`  
- Explication :  
Les list permettent de contenir des objets à la suite, pour récupérer un objet il faut sa position, attention on commence par 0 !  
- En prog : 
```lua
{
    "pouet" [
        "pomme" "poire"
    ]
}

##"pouet"#| +1#|
```  
Résultat : `"poire"`

## dict

- Balise ouvrante : `{`
- Balise fermante : `}`   
- Exemple : `{"poire" "pomme"}`  
- Explication :  
Les dict permettent d'associer une valeur (de tout et n'importe quel type) à une clé (de type str, pos, neg, tuple). La clé permet de récupérer la valeur.  
- En prog : 
```lua
{
    "pouet" {
        "pomme" "poire"
    }
}

#pouet "pomme"#|
```  
Résultat : `"poire"`

## bloc 

- Balise ouvrante : `<`  
- Balise fermante : `>` 
- Exemple : `<N#Exemple I#{"a" "b"}>`  
- Explication :  
Les bloc peuvent être constitué d'un nom, d'un "main", de "base", et d'infos.  
Aucune de ces catégories son obligatoire.  
    - Le nom du bloc, définie avec la balise `N#`, ne sert pas à grand chose, mise à part pour les erreurs cela donne le nom du bloc où l'erreur à été levée.  
    - Le "main" d'un bloc, définie avec la balise `M#`, permet de rendre le bloc appelable et la valeur écrite à coter doit être le nom de la variable (définie dans les infos du bloc) qui contient l'objet à appelé, si cette objet n'est pas appelable cela renvoie l'objet tel quel.  
    - Les "bases" d'un bloc, définie avec la balise `B#`, permet de mettre à des variables une valeur de base, cela permet dans un cas où une variable n'est définie nul part dans le programme de piocher dans les bases en dernier recourt.  
    - Les infos d'un bloc, défini avec la balise `I#`, c'est toute les variables du bloc, comme un dict (voir juste en bas).   

En résumé, un bloc c'est un dict, avec un nom et la possibilité de mettre des valeur par défaut pour certaine variable et de le rendre appelable en mettant le nom de la variable à appeler.  
- En prog : 
```lua
<
    N#"Pouf"
    B#{"pomme" "rouge"}
    M#"début"
    I#{
        "pouet" : acts
            get pomme
        :|
        "début" "fraise" 
    }
>

pouet()
```  
Résultat : `"rouge"`