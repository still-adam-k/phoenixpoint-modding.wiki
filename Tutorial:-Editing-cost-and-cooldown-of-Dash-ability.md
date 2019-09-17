# Tutorial: Editing cost and cooldown of Dash ability
**Before making any changes, backup your game files.**

To change the Dash ability, we will be editing properties located inside Unity assets files in PhoenixPointBackerBuild/PhoenixPointWin64_Data folder

## 1. Locate and export appropriate asset

Download UABE - Unity Asset Bundle Extractor (recommended 32bit version for better compatibility)
File -> Open and locate file resources.asset in PhoenixPointBackerBuild/

Click View -> Search to be able to search for relevant key . We are looking for 'MonoBehaviour Dash_AbilityDef'.
You can also search for '*Dash_AbilityDef' or '*Dash*' ('*' is a wildcard character). Press F3 until you locate the relevant entry

Press 'View Data' to preview the asset content. It should look like this:
UABE will ask you if you want to load additional script data. You can safely click no for now.

Press Export Dump to save it as txt and open in editor of your choice

## 2. Editing File
Exported file has a number of entries that will be interesting for us - most are self explanatory.

`int UsesPerTurn = -1` -1 means indefinite

`UInt8 EndsTurn = 0` 0 - no, 1 - yes`

`float ActionPointCost = 0 `

`float WillPointCost = 3`

`float AmountOfMovementToUseAsRange = 0.35` for Dash indicates how long the character moves in single use. It may have other effect for different abilities

To be able to set cooldown on Dash ability, set 'int UsesPerTurn = 1'

Save and close the file

## 3. Creating a mod from your changes

From UABE, click Import Dump and select text file you just edited. This will bring your changes, but not yet save it in the game assets.

Click File -> ModMaker and choose either:
Create Package File  - allows for reusing your changes, or installing them using UABE
Create Standalone .exe installer - creates an executable that directly applies your changes to the game file

Fill in mod information. The most important fields are:
Base Folder - should point to main game folder where PhoenixPoint.exe is located
Changes done to the files - this should list all the entries that are different from the base asset files. Verify if it contains all the entries you wanted to change.

## 3.5. Testing changes locally without creating a mod file

After editing the txt file and importing back into your assets, close UABE and click Save when prompted. 
This will overwrite your sharedassets0.assets and apply changes you have just made. The asset file is large so the save operation can take some time! 
Now you can open the game and test your changes. New ability costs and cooldowns should be visible in new games as well as existing saves

**Warning:** this will overwrite your base assets files, so the same edits will not appear if you try to create mod package.
To create mod properly, first restore resources.assets and sharedassets0.assets to vanilla versions.