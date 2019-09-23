_Disponible que sur Windows, désolé, j'essayerai pour faire aussi Linux et Mac x3_  

## Mettre en place le langage

- Appuyez sur la touche `Windows` (celle avec la fenêtre) et en même temps la touche `r`
- Ecrivez dans la fenêtre qui apparaît : `%appdata%` et appuyez sur entrée
- Normalement une fenêtre s'ouvre, et créez un nouveau dossier `TCR` dedans
- Téléchargez les fichiers nécessaires ([cliquez ici pour télécharger](https://drive.google.com/uc?authuser=0&id=1lCEkbTUS2f0Et_AmmIzM1byDCfHwd7uP&export=download)).
- Il va surement avoir un message disant que ce logiciel est potentiellement dangereux car il est inconnue, ce qui est logique car pour l'instant il n'y a que moi qui l'a téléchargé x)
- Une fois le `.zip` téléchargé, ouvrez le, et mettez à l'intérieur du dossier `TCR` (que vous avez créez) le **contenue** du dossier `logi` (qui est dans le `.zip`)
- Créez un raccourcie du logiciel `TCRLogi.exe` (`Clic droit sur le logi` -> `Créer raccourcie`) puis mettez le sur le bureau _(comme ça pas besoin de faire plein de manipulation si vous voulez accéder un jour au logiciel)_.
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
- Effacer le chemin, remplacez le par : `%appdata%`
- Puis appuyez sur entrée et cela va vous redirigez vers un autre dossier (`Roaming`) _(si ça ne fonctionne pas, au lieu de `%appdata%` essayez de remplacer par ça : `C:\Users\NOM DE VOTRE SESSION WINDOWS\AppData\Roaming`)_
- Rentrez dans le dossier `TCR`
- Double cliquez sur le logiciel `TCRLogi.exe`
- Validez/Appliquez si besoin, et voilà !
