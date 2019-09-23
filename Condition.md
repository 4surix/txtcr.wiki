Une condition c'est en résumé tout simplement une instruction qui renvoie vrai ou faux, et qui exécute des actions en fonction du renvoie.  
Cela commence par `:` et fini par `:|`.  
Il peut avoir des conditions dans des conditions.  

`: "a" inn "arbre" :|` , c'est une condition qui renvoie vrai.  

Pour rajouter des actions qui s'exécuterons en fonction du renvoie, il faut utiliser `then` pour vrai et `else` pour faux.  
```lua
: "a" inn "arbre"
    then
        aff "a est dans arbre !"
    else
        aff "a n'est pas dans arbre !"
:|
```
  
Vous pouvez aussi mettre `if` mais ce n'est pas obligatoire, cela devient obligatoire quand vous mettez des paramètres.  
```lua
: ("lettre")
    if lettre inn "arbre"
    then
        aff "La lettre est dans arbre !"
    else
        aff "La lettre n'est pas dans arbre !"
:|
```
  
Vous voulez que la condition fait juste des actions ? Alors il suffit d'écrire `acts` !  
Ecrire : 
```lua
: acts 
    set pomme []
    add pomme "rouge"
:|
```
Reviens à écrire : 
```lua
: 1"" == 1""
    then
        set pomme []
        add pomme "rouge"
:|
```
  
Il y a aussi `up`.  
A coter de `up` il faut écrire des comparaisons, si elles sont vrai, cela renvoie en haut de la condition, sinon cela quitte.  
```lua
: ("nbr")
    if =nbr%2; == 0
    then
        set nbr =nbr+7;
    else
        set nbr =nbr-18;
    up nbr < 1000
:|
```
_Si le nombre est un multiple de 2, on additionne 7, sinon on retire 18, puis si le nombre est inférieur à 1000, on revient en haut de la condition et on refait, sinon on quitte._  
  
Notez que la façons d'ont vous écrivez ne change rien, tant que vous respectez les balises et la syntaxes cela fonctionne.  
Ecrire :
```lua
: +1 = +10 then aff
    "pomme"
get poire fraise add (poire
            +1)
:|
```
Reviens à : 
```lua
: +1 = 
    +10 
then aff "pomme" get 
poire fraise add (poire +1)
:|
```
Vous pouvez écrire comme vous voulez, mais écrivez de façons lisible et clair, de façon à ce que vous, et les autres, puissent comprendre facilement vos programmes.  

Rajoutez des commentaires pour rendre cela plus compréhensible pour les autres et pour vous quand vous relirez vos programmes plus tard.  
Un commentaire commence par `//` et fini par `//`.  
```lua
{
    //Condition pour créer des chiffres aléatoirement//
    "crea_nbr_alea" : ("limite") acts
        //Création de la liste qui va contenir les nombres//
        set liste_nbr_alea []
        //Création variable du nom de boucle pour savoir combien de boucle à été faite//
        set boucle +0 //On met +0 car pour l'instant aucune boucle n'est faite//
        //get (comme plein dautre action comme set) exécute les objets appelable//
        get : acts
                //Création nombre aléatoirement entre +1 et +12//
                ale nbr_alea (+1 +12)
                //Ajout du nombre dans la liste//
                add (liste_nbr_alea nbr_alea)
                //Ajout de 1 à la boucle//
                add (boucle +1)
              //Si on a fait moins de boucles que la limite on reviens en haut.//
              up boucle < limite
            :|
        //Retours de la liste de nombre//
        get liste_nbr_alea
    :|
}

crea_nbr_alea(+10)
```