*I'm a little bad in english, so they're maybe some mistake.*
# Sommaire :
 * [Introduction]()
 * [First of all]()
 * [Add trophy]()

## Introduction :
 I will show you how to add trophy with my mod.  
 Only trophy with a number.

## First of all :
 First you will need to create a mod normaly. You need to add the assembly `TrophyManager.dll`.
 In Info.json add the next line :
 ```json
    "Requirements": ["TrophyManager"],
    "LoadAfter": ["TrophyManager"]
 ```
 For the image, his size need to be 86x86. For the one when the trophy is done put "m_" before his name. If you don't know to put for image when the trophy is done, you can use [this](https://github.com/Gorzon38/Mods-Broforce/blob/main/TrophyManager/src/m_template.png).

## Add trophy :
 Create a new function, where you want with any name, and add the following line :
 ```csharp
    static void AddTrophy()
    {
        string FolderPath = mod.Path;

        object[] Trophy_1 = { "DESCRIPTION", FolderPath, "/ExampleImage.png", false, 20, Main.settings.count };

        TrophyDico.trophyIntObjective.Add("NAME OF THE TROPHY", Trophy_1);
    }
 ```
 *(Of course you name the variable in the way you want)*

 *ImagePath* is the variable who have the path of where the image of the trophy are.  
 *Trophy_1* is the variable that have the information of the trophy. You need to put inside the `{}` the following content :
  1. The description who is a `string`.
  2. The path of the folder where are the trophy's image.
  3. The name of the image. If you don't have one, my code will replace to one planned for it.
  4. The boolean for know if the trophy is unlocked. The value need to be `false`.
  5. The goal for have the trophy. For example, if the trophy is to kill 100 mook, the value is 100.
  6. The progression of the trophy who will probably a variable in settings (because he save).  

  Next, for add the trophy to TrophyManager you will need `TrophyDico.trophyIntObjective.Add("NOM DU TROPHE", Trophy_1);`
  * The value of `Key` is the name of the trophy, and the `Value`is the variable where you ahave the information of the trophy.


  Finnaly, add your new function in the `Load` one.