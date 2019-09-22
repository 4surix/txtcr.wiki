_Disponible que sur Windows, désolé, j'essayerai pour faire aussi Linux et Mac x3_  

## Mettre en place le langage

- Appuyez sur la touche `Windows` (celle avec la fenêtre) et en même temps la touche `r`
- Ecrivez dans la fenêtre qui apparaît : `%appdata%` et appuyez sur entrée
- Créez un nouveau dossier `TCR`
- Mettez à l'intérieur le contenue du dossier `logi`, il suffit de cliquer sur un fichier puis de cliquer sur `Download` [(cliquez ici pour accéder au dossier)](https://github.com/4surix/txtcr/tree/master/logi).  
- Créez un raccourcie du logiciel `TCRLogi.tcr` (`Clic droit sur le logi` -> `Créer raccourcie`) puis le mettre sur le bureau
- Et c'est bon ! 

## Associer l’extension .tcr au langage

- Cliquez droit sur un fichier qui a comme extension `.tcr`
- Cliquez sur `Propriété` (Tout en bas)
- Cliquez sur `Modifier` (Vers le milieu avec l'indication `S'ouvre avec`)  
- **Windows 7**  
    - Cliquez sur `Parcourir` (Tout en bas)  
- **Windows 8/10**  
    - Cliquez sur `Plus d'application`  
    - Cliquez sur `Rechercher une autre application sur ce PC` (Tout en bas)  
- Appuyez sur la barre, avec le nom des dossiers tout en haut, dans une zone vide
- Un chemin va apparaître surligné en bleu
- Effacer le chemin, remplacez le par : `%appdata%` , et si ça ne fonctionne pas essayez ça : `C:\Users\NOM DE VOTRE SESSION WINDOWS\AppData\Roaming\TCR`
- Puis appuyez sur entrée
- Double cliquez sur le logiciel `TCRLogi.exe`
- Validez si besoin, et voilà !
