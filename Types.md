## dict

- Balise : `{}`  
- Exemple : `{"poire" "pomme"}`  
- Explication :  
Les dict permet d'associer une valeur (de tout et n'importe quel type) à une clé (de type str, pos, neg, tuple). La clé permet de récupérer la valeur.  
- En prog : 
```lua
{
    "pouet" {
        "pomme" "poire"
    }
}

#"pouet"|"pomme"#
```  
Résultat : `"poire"`

## list  

- Balise : `[]`  
- Exemple : `["pouet" +12]`  
- Explication :  
Les list permettent de contenir des objets à la suite, pour récupérer un objet il faut sa position, attention on commence par 0 ! ex : #inst_list|+0#  
- En prog : 
```lua
{
    "pouet" [
        "pomme" "poire"
    ]
}

#"pouet"|+1# 
```  
Résultat : `"poire"`
## tuple

- Balise : `()`  
- Exemple : `(-14 "buisson")`  
- Explication :  
C'est pareil que les list, sauf qu'un tuple ne peut pas être modifier !  
- En prog : 
```lua
{
    "pouet" (
        "pomme" "poire"
    )
}

#"pouet"|+1# 
```  
Résultat : `"poire"`
## str

- Balise : `"`  
- Exemple : `"Pomme de terre"`  
- Explication :  
Les str c'est du texte tout simplement, on peut mettre tout est n'importe quoi dedans, sauf 2 exceptions :  
    - `"` : Et oui, si vous remettez la balise dedans, cela va fermer le str, du coup il faut utiliser `\` juste avant pour l'ignorer  
    - `:` : Comme pour l'autre symbole, utilisez `\` pour l'ignorer, mais c'est seulement nécessaire si le texte est dans une condition  
Vous pouvez aussi utiliser les retours à la ligne `\n` et les tabulations `\t`  
Les redirections ne sont utilisable que si vous mettez `r` juste avant le str, exemple : `r"pouf #paf#"`  
Les str avec redirection peuvent être utilisés sans être appelés, si vous les appelez vous pouvez passez en paramètre des valeurs
- En prog : 
```lua
{
    "pouet" r"pomme #paf#"
}

"pouet"({"paf" "haricot"})
```  
Résultat : `"pomme haricot"`
  
## bytes

- Balise : `'`  
- Exemple : `'Armoire'`  
- Explication :  
Il n'y a pas vraiment de particularité (pour le moment en tout cas) avec ce type, c'est, en résumé, comme le type str, sauf qu'on le manipule avec des nombres
- En prog : 
```lua
{
    "pouet" 'arbre'
}

#"pouet"|+0# 
```  
Résultat : `+97`

## pos

- Balise : `+`  
- Exemple : `+123`  
- Explication :  
Ce sont les nombres positifs, il peuvent s'additionner, se soustraire, être entier ou décimal, bref ce sont des nombres  
- En prog : 
```lua
{
    "pouet" +12
}

=#pouet#+10 
```  
Résultat : `+22`

## neg

- Balise : `-`  
- Exemple : `-456`  
- Explication :  
Pareil que les pos mais cela concerne les nombres négatifs
- En prog : 
```lua
{
    "pouet" -16.5
}

=#pouet#-5.5
```  
Résultat : `-22`
## bool

- Balise : `1` et `0`
- Exemple : `1"C'est vrai"`
- Explication :  
Les bool indique si c'est vrai `1` ou faux `0`, et possède un commentaire personnalisable qui est comme un str  
- En prog : 
```lua
{
    "pouet" 1"C'est vrai"
}

: pouet == 1"Oui" :
```  
Résultat : `1""`
## none  

- Balise : `O`
- Exemple : `O"C'est vide"`
- Explication :  
Les none c'est... rien, qu'on renvoie par exemple dans une condition si on ne veux rien renvoyer, ils possède aussi un commentaire personnalisable qui est comme un str  
- En prog : 
```lua
{
    "pouet" O"Il n'y a un aucun"
}

: pouet == 0"Nul" :
```  
Résultat : `1""`
## calc

- Balise : `=`  
- Exemple : `=3*(10+2)`  
- Explication :  
C'est le façons de faire des calculs, les redirections peuvent être utilisée, exemple : `=6*#nbr_oiseaux#+2`  
Ils peuvent être utilisés sans être appelés, si vous les appelez vous pouvez passez en paramètre des valeurs, utile si vous avez mit des redirections
- En prog : 
```lua
{
    "pouet" =#nbr#+10
}

pouet({"nbr" +5})
```  
Résultat : `+15`

## cond

- Balise : `:`  
- Exemple : `: "a" inn "arbre" :`  
- Explication :  
Les conditions sont composées de comparaisons et/ou d'actions, elles sont obligatoirement appelable
- En prog : 
```lua
{
    "lettre" "a"
    "pouet" : lettre inn mot
         then
             <get< r"#lettre# est dans #mot# !"
    :
}

pouet({"mot" "arbre"})
```  
Résultat : `"a est dans arbre !"`
## result

- Balise : `Aucune`  
- Exemple : `((+1 +4 +5), "pomme")`  
- Explication :  
Les result sont un type un peu spécial, on ne peut pas en créer, et on l'obtient si il y a plusieurs renvoie dans une  condition. C'est une sorte de mélange d'un tuple et d'un dict, le tuple contient les valeurs dans leur ordre d'envoie, et le dictionnaire contient les valeurs en fonction de l'action qui les as envoyées.  
- En prog : 
```lua
{
    "pomme" "rouge"
    "pouet" : acts
        <ale< (+0 +10) (+4 +13)
        <get< pomme
    :
}

pouet()
#pouet()|"ale"#
#pouet()|"ale"|+1#
```  
Résultats :  
`((+4 +12), "rouge")`  
`(+4 +12)`  
`+12`  