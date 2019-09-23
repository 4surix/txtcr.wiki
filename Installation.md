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

- Si vous n'avez pas de fichier qui a comme extension `.tcr` :
  - Vérifiez que vous voyez bien les extensions de fichiers affichés (`.png`, `.txt`, ect...)
  - Si vous ne les avez pas, voici un tuto : [_source_](https://www.astuces-aide-informatique.info/296/extension-fichier-windows)
      - **Windows 7** : 
        - Ouvrir l’explorateur de fichiers (ouvrir un dossier par exemple)
        - Cliquer sur l’onglet Organiser
        - Sélectionner Options des dossiers et de recherche
        - Cliquer sur l’onglet Affichage
        - Décocher la case Masquer les extensions des fichiers dont le type est connu
      - **Windows 8/10** : 
        - Ouvrir l’explorateur de fichiers (ouvrir un dossier par exemple)
        - Cliquer sur l’onglet Affichage
        - Sélectionner les Options (dans le ruban à droite)
        - Sélectionner Modifier les options des dossiers et de recherche
        - Cliquer sur l’onglet Affichage
        - Décocher la case Masquer les extensions des fichiers dont le type est connu
  - Clic droit sur le bureau ou dans un dossier
  - Cliquez sur `Nouveau`
  - Choisissez `Document texte` _(ou autre, le but c'est d'avoir un nouveau fichier)_
  - Le fichier va apparaître, effacez son nom et son extension, il faut qu'il n'y a plus de texte, puis écrivez un nom qui vous passe par la tête et à la fin écrivez `.tcr`, exemple : `pouet.tcr`
  - Appuyez sur entrée, un message va surement vous dire si vous êtes sûr de modifier l’extension du fichier, car modifier une extension peut rendre le fichier inutilisable, ici c'est un nouveau fichier et un veux un fichier en `.tcr` donc vous validez. Et c'est fini ! 
- Cliquez droit sur un fichier qui a comme extension `.tcr`
- Cliquez sur `Propriété` (Tout en bas)
- Cliquez sur `Modifier` (Vers le milieu avec l'indication `S'ouvre avec`)  
- **Windows 7** :
    - Cliquez sur `Parcourir` (Tout en bas)  
- **Windows 8/10** :
    - Cliquez sur `Plus d'application`  
    - Cliquez sur `Rechercher une autre application sur ce PC` (Tout en bas)  
- Appuyez sur la barre, avec le nom des dossiers tout en haut, dans une zone vide
- Un chemin va apparaître surligné en bleu
- Effacer le chemin, remplacez le par : `%appdata%`
- Puis appuyez sur entrée et cela va vous redirigez vers un autre dossier (`Roaming`) _(si ça ne fonctionne pas, au lieu de `%appdata%` essayez de remplacer par ça : `C:\Users\NOM DE VOTRE SESSION WINDOWS\AppData\Roaming`)_
- Rentrez dans le dossier `TCR`
- Double cliquez sur le logiciel `TCRLogi.exe`
- Validez/Appliquez si besoin, et voilà !
