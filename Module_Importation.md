Vous pouvez importer des modules dans votre programme.  

Pour cela il faut que le(s) module(s) soit dans le même dossier que le fichier lancé au début, ou alors que le(s) module(s) soit dans le dossier `modules` du dossier du langage (`TCR`) .  
  
Voici un exemple d'importation du module `math` :  
```lua
<#math#|>

ackermann(+2 +2)
```

Comme vous l'aurez vu on utilise les balises des blocs (`<>`) et des redirections (`##|`) pour les importations.  

Pour accéder à une variable d'un module importé il suffit juste d'écrire son nom (comme dans un programme normal).  

Dans le dossier `modules` du dossier du langage vous pouvez modifier les modules à l'intérieur ou en rajouter/enlever.