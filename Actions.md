Une action peut effectuer plusieurs fois son action.  
Ecrire `~` derrière une action permet de renvoyer son resultat au lieu de l'enregistre dans une variable.  
  
## aff
Affiche une ou plusieurs valeur(s)  
Exemple :  
- `aff "Pomme !" #poire# paf()`

## ped
Demande une valeur en affichant un texte si définie et la renvoie ou l'enregistre dans une variable  
Exemple :
- `ped pomme "pomme :"` Demande, affiche `pomme :` et enregistre dans la variable pomme
- `~ped pomme` Demande et affiche la variable pomme puis renvoie

## add
Ajoute valeur à variable  
Exemple :  
- `add (pomme +1)` Ajoute 1 à pomme (pomme doit être de type pos, neg ou list)
- `add (pomme {"pouf" "paf"})` Ajoute la clé "pouf" avec sa valeur "paf" à pomme (pomme doit être un dict)
- `add (pomme "a" nouv_pomme)` Ajoute "a" à pomme (pomme doit être un str) mais au lieu de modifier pomme, cette fois ci cela enregistre la nouvelle valeur dans nouv_pomme

## del
Supprime la variable  
Exemple :  
- `del pomme poire` Supprime la variable pomme et poire

## eli
Elimine valeur à variable  
Exemple :  
- `eli (pomme +1)` Enlève 1 de pomme (pomme doit être un pos, neg, list ou dict)
- `eli (pomme "a" nouv_pomme)` Enlève "a" de pomme (pomme doit être un str, list ou dict) et enregistre la nouvelle valeur dans nouv_pomme

## set
Changer la valeur de variable (si n'existe pas créer une variable)  
Exemple :  
- `set pomme "poire"` la variable pomme vaut maintenant "poire"

## get
Retourne valeur(s)/variable(s)  
Exemple :    
- `get pomme` Retourne la valeur de la variable pomme

## typ
Récupère le type d'une variable/valeur  
Exemple :  
- `typ type_pomme pomme` Récupère le type de la valeur de la variable pomme et le met dans la variable type_pomme
- `~typ pomme` Récupère le type de la valeur de la variable pomme et le renvoie

## len
Récupère le nombre d'élément d'un objet  
Exemple :  
- `len taille_pomme pomme` Enregistre le nombre d’élément de pomme dans la variable taille_pomme

## ale
Créer un nombre entier/décimal aléatoirement  
Exemple :  
- `ale nbr_alea (+1 +8)` : Créer un nombre aléatoirement entre 1 et 8 et l'enregistre dans la variable nbr_alea
- `~ale (+3 +12 +4)` : Renvoie un nombre créer aléatoirement entre 3 et 12 avec 4 chiffres après la virgule

## now
Donne l'heure actuel d'un fuseau horaire  
Exemple :  
- `now heure ("h" "s")` : Récupère l'heure UTC actuel et enregistre l'heure, les minutes et les secondes sous forme de liste dans la variable heure
- `~now ("A" "J" "Asia/Tokyo")` : Renvoie l'année, le mois et le jour actuel du fuseau horaire Asia/Tokyo

## err  
Lève une erreur  
Exemple :  
- `err "Il fallait mettre un dict !"` : Lève une erreur avec comme message "Il fallait mettre un dict !"

## try
Essaye de faire quelque chose  
Exemple :  
- `~try (cond())` : Essaye d'appeler 'cond' et d’exécuter ses actions, si tout ce passe bien renvoie le résultat, sinon renvoie l'erreur mais ne coupe pas le programme  
- `~try (cond() "Ho mince !")` : Essaye d'appeler 'cond' et d’exécuter ses actions, si tout ce passe bien renvoie le résultat sinon renvoie "Ho mince !"
- `try fraise (cond() "Ho mince !")` : Essaye d'appeler 'cond' et d’exécuter ses actions, si tout ce passe bien enregistre le résultat dans la variable fraise, sinon enregistre "Ho mince !"

## cvt
Convertie la valeur en le type choisie  
Exemple :  
- `~cvt (pos pomme)` : Convertie et renvoie la valeur de la variable pomme en pos  
- `~cvt (pos "5")` : Convertie et renvoie la valeur "5" de type str en pos  
- `cvt fraise (str pomme)` : Convertie et sauvegarde dans la variable fraise la valeur de la variable pomme en str  