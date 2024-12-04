The [Frost API](https://frost.met.no/index.html) provides [free access](https://www.met.no/en/free-meteorological-data) to [MET Norway's](https://www.met.no/) archive of historical weather and climate data.
Titantuner can be used with data from Frost using your [user client Id](https://frost.met.no/authentication.html):
```bash
titantuner [-p <port>] [--frostid <frostId>]
```
Dato and variable for the data to download can then be chosen from the menu:

![frost_menu](extras/pictures/frost_menu.png)
