Control how pilot would work. Should be a `json` file.

## Common settings
* `Mode`: See [Config file](https://github.com/DiruSec/gbf-autopilot/wiki/Config-file).  
* `Party.Group`: `int`. Number for which group of party should be used.
* `Party.Deck`: `int`. Number for which deck of party should be used.
* `Party.Set`: `string`. Option: `A` | `B`  
Which party set should be used.
* `Summon.Preferred`: `array`  
Define an array which includes summons that you would like to used in battle.  
ex. `["カグヤ", "ホワイトラビット", "ブラックラビット"]`.  
Write summon's name that matches your game language.  
* `Summon.Attribute`: `string`. Option: `Fire` | `Water` | `Wind` | `Earth` | `Light` | `Dark` | `Misc`
Attribute group when searching for summons.  
Won't be effected by language.  
* `Summon.Reroll`: `boolean`. Do a trial battle to reroll summon when existing summon dosen't match what you preferred.  
Seems not working now.

* `Lua.Script`: `string`. Path for combat script.  
ex. `scripts/Halo/VeryHard.lua`

## Event mode
* `Event.Url`: `string`. URL for quest selection page which include target quest.  
ex. `http://game.granbluefantasy.jp/#quest/extra`
* `Quest.Url`: `string`. URL for quest.  
ex. `http://game.granbluefantasy.jp/#quest/supporter/510031/5`

## Scheduling mode
* `Lua.SchedulingScript`: `string`. Path for scheduling script.   
ex. `scripts/Schedule/AutoHard.lua`