This page will only cover GLOOME's extensions to GAMEINFO, for information about standard GAMEINFO, see the [GAMEINFO page on the ZDoom wiki](http://zdoom.org/wiki/GAMEINFO)

GAMEINFO is a special lump that is parsed even before GLOOME starts loading fully. It can be used to influence how the game loads. This must not be confused with the GameInfo section in a MAPINFO lump.

### GLOOME-specific keys
* **TICRATE = \<ticrate\>**  
Changes the engine ticrate from the default of 35 to a user-defined value.