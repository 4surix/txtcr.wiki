Il y a différentes opérations disponible pour les calculs, les voici :  

_Attention pour les personnes calées en math, j'utilise très certainement beaucoup de terme maladroit car je ne connais pas les termes exacte, du coup ne vous arrachez pas trop les cheveux à chaque fois que vous votez un truc faux xP_

## +
Bien évidement l'addition, on additionne un ou plusieurs chiffre/nombre à un chiffre/nombre.  
Exemple :  
```lua
=1+2+3
```
Résultat : `+6`
## -
Avec l'addition il y a son inverse, la soustraction.  
Exemple : 
```lua
=1-2-3
```
Résultat : `-4`
## *
Puis la multiplication, l'"amélioration" de l’addition, qui consiste à additionner un élément par lui-même n fois.  
Exemple :  
```lua
=1*2*3
```
Résultat : `+6`
## _
Et maintenant...  
Utilisateur aléatoire : Attend quoi ? Ce n'est pas `/` la division ?  
Qui a dit que j'allais parler de la division ?
On à vu plus haut que `*` est une "amélioration" de `+`, 2*4 = 2+2+2+2 = 8  
Donc `_` est une "amélioration" de `-`, qui consiste à soustraire un élément par lui-même n fois, 2_4 = 2-2-2-2 = -4  
Exemples :  
- `10 _ 4 = 10 - 10 - 10 - 10 = -20` | `10 * 2 = 10 + 10 = 20`
- `10.5 _ 4.5 = -23.625` | `10. * 2.25 = 23.625`
- `10.55 _ 4.55 = -24.00125` | `10.55 * 2.275 = 24.00125`
- `12 _ 0 = 0` | `12 * 0 = 0`
- `8 _ 1 = 8` | `8 * 1 = 8`
- `4 _ 6 = -16` | `4 * 6 = 24`
- `-6 _ 3 = +6` | `-6 * 3 = -18`
- `10 _ 2 = 10 - 10 = -10 _ 2 = -10 - -10 = 0`

Exemple :  
```lua
=1_2_3
```
Résultat : `+0`
## /
Et maintenant voilà la division !  
Exemple :  
```lua
=1/2/3
```
Résultat : `+0.166666666...`
## %
Et le modulo, le reste d'une division !  
Exemple :  
```lua
=1%2%3
```
Résultat : `+1`
## ^
Le signe de la puissance !  
C'est l'"amélioration" de la multiplication, qui consiste à multiplier un élément par lui-même n fois, 2^4 = `2*2*2*2` = 16  
Exemple :  
```lua
=1^2^3
```
Résultat : `+1`
## V
Le symbole pour les racines, et j'ai bien dit **racines**, pas racine carré.  
Pourquoi avoir choisie `V` ? Parce que c'est ce qu'on obtient quand on retourne `^`, tout simplement.  
Pour faire une racine carré il suffit de mettre 2, pour une racine au cube 3, ect... vous avez comprit.  
`9V2` = `3` (racine carré de 9, c'est 3, la base), `6^4V4` = `+6`  
Exemple :  
```lua
=1V2V3
```
Résultat : `+1`