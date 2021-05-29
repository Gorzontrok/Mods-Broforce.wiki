# Sommaire :
 * [Introduction](https://github.com/Gorzon38/Mods-Broforce/wiki/%5BFR%5D-Trophy-Manager#introduction-)
 * [Pour commencer](https://github.com/Gorzon38/Mods-Broforce/wiki/%5BFR%5D-Trophy-Manager#pour-commencer-)
 * [Ajouter des trophés ou un seul](https://github.com/Gorzon38/Mods-Broforce/wiki/%5BFR%5D-Trophy-Manager#ajouter-des-trophés-ou-un-seul-)

## Introduction :
 Je vais vous montrez comment ajouter des trophés dans mon mod.  
 Des trophés seulement avec un nombre mais si vous savez vous débrouillez vous pourrez en faire un plus complexe.

## Pour Commencer :
 Tout d'abord vous aurez besoin de créer un mod normalement. Rajouter simplement la réference `TrophyManager.dll`.  
 Dans Info.json du mod vous devrez rajouter :
 ```json
    "Requirements": ["TrophyManager"],
    "LoadAfter": ["TrophyManager"]
 ```

 Pour l'image, la taille devra être 86x86. Pour l'image quand le trophée est fait vous devrez mettre un "m_" devant son nom. Si vous ne savez pas quoi mettre sur l'image, vous pouvez prendre [ceci](https://github.com/Gorzon38/Mods-Broforce/blob/main/TrophyManager/src/m_template.png).

## Ajouter des trophés ou un seul :
 Créez une nouvelle fonction, où vous voulez et avec n'importe quel nom, et ajouter les éléments suivant :
 ```csharp
    static void AddTrophy()
    {
        string FolderPath = mod.Path;

        object[] Trophe_1 = { "DESCRIPTION", FolderPath, "/ExampleImage.png", false, 20, Main.settings.count };

        TrophyDico.trophyIntObjective.Add("NOM DU TROPHE", Trophy_1);
    }
 ```
 *(Bien sur nommer les variables comme vous le souhaitez, juste retrouvez vous.)*

 *ImagePath* est la variable permettant d'avoir le dossier où sont actuellement vos image de trophé.
 *Trophy_1* est la variable pour "déclarez" les informations du trophé. le contenue doit être le suivant dans les `{}` : 
  1. La description qui est une `string`.
  2. Le path du dossier où sont actuellement vos image de trophé.
  3. Le nom de votre image. Si vous en avez pas, l'image sera remplacer par une image prévu à cette effet.
  4. Le boolean pour savoir si le trophé est débloquez. Mettre sur `false`.
  5. L'objectif du trophé. Par exemple si le trophé est : "Tuez 100 terrorist", la valeur ici doit être 100.
  6. La progression du trophé qui sera probablement une variable dans settings (car il sauvegarde).  

  Enfin pour ajouter votre trophé a TrophyManager vous aurez besoin de `TrophyDico.trophyIntObjective.Add("NOM DU TROPHE", Trophy_1);` 
  * La valeur `Key` est le nom du trophé et `Value` la variable qui contient les info du trophé.

Enfin, rajouter votre nouvelle fonction dans la fonction `Load`.