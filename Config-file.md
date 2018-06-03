`config.ini` in root dictionary for define auto pilot mode.  
More settings should be defined in scenario config file.  

Note: **THIS IS NOT THE COMPLETE CONFIG FILE.**

## [General] section
* `Language`: `en` | `jp`  
Define game language. Used for searching game window.
* `Mode`: `Event` | `EventTreasure` | `Scheduling` | `SummonReroll` | `Trial` | `Leech` (needs extension)  
Define pilot mode. Default is `Event`.  
Althought named `Event`, it can still be used in Free Quest or Extra Quest. Main Quest not tested yet.  
* `ScenarioConfig`
Define `json` config file path here, which will be used for detailed config.
Format should match the mode you set in `mode` section.