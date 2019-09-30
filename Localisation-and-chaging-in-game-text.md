Phoenix Point uses _I2 Localization_ framework from asset store to deliver all of text localisations. Localisation seems to be downloaded from Google docs directly, although it may be cached somewhere.

Interesting classes in code: _LocalizationManager_, _I2Loc_, _I2Loc.BasePersistentStorage_

# Loading your own localization files into the game

## Prepare localization csv files

This will assume you will put your csv files into _PhoenixPointBackerBuild/LocalizationFiles_
Create a csv file with name of corresponding categories(see appendix) and the following format (and example):
```
Key,Type,Desc,English,Bulgarian [bg],UI_Tester,Chinese (Simplified)
KEY_HAVEN_RECRUIT_BUTTON_TT,Text,Havens screen tooltip,Recruit this soldier,Наеми този войник,rekrutieren diesen Soldaten,自动攻击炮塔(TEST)
```
The _KEY..._ identifiers can be found in asset data in LocalizationKey property for particular asset.
You can also export localizations that are already in game (see below)

## Extend code to import csv files as translation source

Add following code to _LocalizationManager.AddSource_ method (after update from google, before blocks loading language and updating dictionary)

```
foreach (string category in Source.GetCategories(false, null))
{
    string fileName = string.Format("LocalizationFiles\\{0}.csv", category);
    if (File.Exists(fileName))
    {
        string csv = File.ReadAllText(fileName);
        Source.Import_CSV(category, csv, eSpreadsheetUpdateMode.Merge, ',');
    }
}
```

On game load texts should be updated based on your stored localization files. For some reason, even though update mode is set to Merge, it sometimes complains it cannot find keys if you don't inlcude all of them. Go figure.


# Exprorting current localization files from game

You need to run the following code in any method that deals with localization sources (tested inside _LocalizationManager.AddSources_)

```
    foreach (string cat in Source.GetCategories(false, null))
    {
        File.WriteAllText(string.Format("LocalizationFiles\\{0}.csv", cat), Source.Export_CSV(cat, ',', true));
    }
```
This will create list of all available localization labels that are easy to modify and import again

# List of category names for localization (as is - spaces are part of category name)
* Abilities
* Analytics
* Base Screen
* Body parts
* Character Progression
* Character Status
* Characters and classes
* Damage types
* Diplomacy and Factions
* Equipment
* Equipping Screen
* GeoEvents
* GeoHavens
* Geoscape Objectives
* Geoscape
* Haven Screen
* Loading Tips
* Manufacture Screen
* Missions
* Mutation Screen
* Names
* Objectives
* Opening Screen
* Options Screen
* PH_Localization
* Redundant
* Research Screen
* Research
* Roster Screen
* Sheet5
* Sheet6
* Tactical
* Tutorial
* Xbox