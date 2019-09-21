# Goal
Be able to change in-game texts

# What is established so far
- PP uses _I2 Localization_ framework from asset store
- text are obtained based on LOCALIZATION_KEY (property is present on some of the assets)
- text are stored somewhere within resources. There is class I2.Loc.LocalizationManager that deals with localization set up, and it's populated either from GameUtl.GetGlobalSources() or LocalizationManger.GlobalSources
- GlobalLocSources is a MonoBehaviour, so it may get registered somewhere within resources.assets?
- there doesn't seem to be any obvious file with localization in name. If it's somewhere within assets, i must inside one the .asset files

# What we want to know
- Where are localization files stored
- How to modified localization
- How to distribute changes