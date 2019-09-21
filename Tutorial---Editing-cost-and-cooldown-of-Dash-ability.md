# Tutorial: Editing cost and cooldown of Dash ability

To change the Dash ability, we will be editing properties located inside Unity assets files in _PhoenixPointBackerBuild/PhoenixPointWin64_Data_.

**Before making any changes, backup your game files, or at least _resource.assets_ and _sharedassets0.assets_ from above folder**


## 1. Locate and export appropriate asset

Download UABE - [Unity Asset Bundle Extractor](https://github.com/DerPopo/UABE) (recommended 32bit version for better compatibility)

![UABE main screen](https://i.ibb.co/Y2ss32f/1.png)

File -> Open and locate file resources.asset in PhoenixPointBackerBuild/

_Note_: to save some time, this only loads a subset of asset files. For full assets list, on the file list screen set filtering to *.asset files and select all. This might take considerably more time to load

![UABE open resource assets](https://i.ibb.co/FY9rNrz/2.png)

Click _View -> Search by Name_ to be able to search for relevant key . We are looking for `MonoBehaviour Dash_AbilityDef`.
You can also search for `*Dash_AbilityDef` or `*Dash*` (`*` is a wildcard character). Press F3 until you locate the relevant entry

Press _Tools->Get script information_ to be able to see the fields of the script. UABE will ask you for location of Unity dll, but you can safely click _Cancel_ on all of them

Press _View Data_ to preview the asset content. It should look like this:

![UABE resource view](https://i.ibb.co/dJ7mD3z/3.png)


While keeping the asset highlighted, press _Export Dump_ to save it as .txt and open in editor of your choice.

## 2. Editing File
Exported file has a number of entries that will be interesting for us - most are self explanatory.

![Text file view](https://i.ibb.co/XpGbcFK/4.png)

`int UsesPerTurn = -1` -1 means indefinite

`UInt8 EndsTurn = 0` 0 - no, 1 - yes`

`float ActionPointCost = 0 `  1.0 is whole of your action points (4AP), use fractions for less cost

`float WillPointCost = 3`

`float AmountOfMovementToUseAsRange = 0.35` for Dash indicates how long the character moves in single use. It may have other effect for different abilities

set `int UsesPerTurn = 1` for a cooldown on Dash ability and `float ActionPointCost = 0.25 ` to give it 1 AP cost

Save and close the file.

## 3. Creating a mod from your changes

In UABE click _Import Dump_ and select text file you just edited. This will bring your changes, but not yet save it in the game assets.

Click _File -> ModMaker_ and choose either:

Create Package File  - allows for reusing your changes, or installing them using UABE
Create Standalone .exe installer - creates an executable that directly applies your changes to the game file

![UABE mod creation screen](https://i.ibb.co/pdGbs9w/5.png)

Fill in mod information. The most important fields are:
Base Folder - should point to main game folder where PhoenixPoint.exe is located
Changes done to the files - this should list all the entries that are different from the base asset files. Verify if it contains all the entries you wanted to change.

## 3.5. Testing changes locally without creating a mod file

After editing the txt file and importing back into your assets, close UABE and click Save when prompted. Choose different name for each file (eg. _sharedassets0.assets.modded_ ) as the originals are locked while UABE is open. The _sharedassets0_ file is large so the save operation can take some time.

Close UABE, navigate to _PhoenixPointBackerBuild/PhoenixPointWin64_Data_  , backup the original _sharedassets0.assets_ file and change name of _sharedassets0.assets.modded_ to _sharedassets0.assets_.

Now you can open the game and test your changes. New ability costs and cooldowns should be visible in new games as well as existing saves

![In game effect](https://i.ibb.co/3MMzwFL/6.png)
