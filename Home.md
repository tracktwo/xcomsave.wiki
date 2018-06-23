# First Draft Disclaimer
I know this isn't much but we gotta start somewhere. Forgive my negligence to the appropriate writing style of wikis for now.  
To clarify for anyone not used to wikis: the maintainer of this repo is [**@tracktwo**](https://github.com/tracktwo), not me. Don't wanna come off as an impostor.  
I, [**@Erquint**](https://github.com/Erquint), just wrote the first draft of this page here.  
I don't know if this wiki is gonna take off at all, but if it does, anybody may have edited it down the line.  
Maybe [**@tracktwo**](https://github.com/tracktwo) is gonna hate the idea and lock this down, let's wait and see...  

# Tools
So far I have mostly used online utilities as opposed to desktop ones.  
I know desktop ones are often better and even these may not be the best out there, just something I used successfully  
* [**Diff**checker](https://www.diffchecker.com) is suitable even without structural JSON parsing, since **xcom2json** prints output in a line-friendly way.  
Simple and quick.  
* [JSON Diff](http://www.jsondiff.com/) supports structural JSON parsing but takes ages to load if diffing the full save file.  
Not recommended for full-save diff-check.  
Also watch out for the actual structure of the output JSON, this tool like to reorder table elements.  
Arrays often end up above their implicit names.  
* [Code Beautify JSON Viewer](https://codebeautify.org/view/jsonviewer) has a Tree Viewer option, which is useful for inspecting the JSON structure.  
It numbers the array positions — that may come in handy. But has to parse the structure so it takes a short while to process.  
* [XCOM ToolBoks](https://www.nexusmods.com/xcom/mods/79) wasn't fully updated for EW. **Do not use it for writing anything unless you play an older version of the game.**  
It is suitable for read-only parsing of the save files though.  

# XCOM: Enemy Unknown

# XCOM: Enemy Within
*(May apply to other ones, confirmations required)*  


I was looking to respec a soldier. Basic class abilities specifically.  
Both `"name": "aAbilities"` turned out to be red herrings.  
*(Perhaps a mistake due to be fixed unless the tags are taken straight out of the game)*  

`"name": "aUpgrades"`, contained within each soldier profile (`"class_name": "XComStrategyGame.XGStrategySoldier"`) contains the soldiers' abilities or "perks" as it is common to call them.  
It's an integer array but, as far as I have seen, the values inside are coalesced booleans.  
I believe this array contains swatches for all abilities in the game.  
Of 172 positions, at most 48 (12 per basic 4 classes) can correlate to basic abilities.  
Once we know which those are — we can respec them by simply setting all of them to `0`(`false`) too since the rank is stored separately.  
Next step is to figure out array positions for varuous abilities.  

Mayhap even make them parse out more descriptively in its own table as opposed to an array. Arrays aren't very handy to work with by hand...  
*(On a sidenote, I could start making a GUI for it since [**@tracktwo**](https://github.com/tracktwo) isn't doing it yet. Don't expect much though.)*  

At first sight, they seem to be clumped together but the order is somewhat messed up. It could be `18 - 30` but needs confirmation.  

Known positions:
* 21 Suppression  
* 22 Shredder Rocket  

# XCOM 2

# Unknown
*(Not to be confused with XCOM: Enemy Unknown)*  

[**@shaygover**](https://github.com/shaygover) forked this project's code and seems to have tried to start collecting this kind of info on his own [here](https://github.com/shaygover/xcomsave/blob/master/KNOWN.md) but haven't designated which game this info pertains to if it even matters...  
