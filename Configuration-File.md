# Configuration File

* [Configuration File Details](#configuration-file-details)
* [Error Codes](#error-codes)

## Configuration File Details

The following are the only valid parameters for the config file.  Each parameter is separated from its value by the equal sign.  Duplicate parameters will override previous values.  Any parameter omitted from the config file will result in the default value being used as documented in the requirements.

1.	number_of_scenarios – This is an integer value between 1 and 10 000 (default 3)
2.	location_distribution – Is the distribution of locations to generate between valid continents listed below.  Each continent is listed by short name with a colon separating the distribution value and short name.  A comma separates each continent. (default equal distribution)
  a.	AF - Africia
  b.	NA = North America
  c.	OC = Oceania
  d.	AN = Antarctica
  e.	AS = Asia
  f.	SA = South America
  g.	EU = Europe
3.	number_of_locations – This is the number of locations to generate between 1 and 100 (default 7)
4.	connections – This is the list of connections between main logistics bases.  The list of main logistics bases is automatically inferred from the set of connections.  If the scenario only includes one base it will be self-referenced (i.e. CYTR:CYTR).  ICAO airport codes will be used to denote airports and their connection pair will be separated by a colon.  Each connection pair will be separated by a comma. (default CYTR:EDDK)

defaultconfig.cfg
```
number_of_scenarios=3'
location_distribution=NA:0.2,AS:0.5,AF:0.2,EU:0.1,OC:0.0,AN:0.0,SA:0.0
number_of_locations=7
connections=CYTR:EDDK
```

## Error Codes

* CONFIG_OK (0) - No errors, everything is parsed correctly.
* CONFIG_FILE_ERROR (-1) - File does not exist.
* CONFIG_STATE_ERROR (-2) - my_state is not set.
* CONFIG_KEY_ERROR (-3) - Unknown parameter in file.
* CONFIG_SCENARIO_ERROR (-4) - Number of scenarios is outside valid values.
* CONFIG_LOCATION_ERROR (-5) - Number of locations is outside valid values.
* CONFIG_DISTRIBUTION_ERROR (-6) - Distribution doesn't add to 1 or includes invalid continent.
* CONFIG_BASE_ERROR (-7) - Base doesn't exist in the common airport list.
* CONFIG_SET_DEFAULT_ERROR (-8) - Unable to set default values.
