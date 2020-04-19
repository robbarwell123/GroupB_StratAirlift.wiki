# User Documentation

**Table of Contents**

- [Introduction](#introduction)
- [How to Compile](#how-to-compile)
- [How to Use](#how-to-use)
- [Example on Program Output](#examples-on-program-output)
- [Key Functions](#key-functions)
- [Feature Descriptions](#feature-descriptions)
- [Configuration File](#configuration-file)
- [Cases where program will not work](#cases-where-program-will-not-work)

## Introduction

Strategic Airlift Input Generator is a complementary input component to the strategic airlift simulator which is used to test Canada's Defence airlifting abilities across the world using defined scenarios. It serves as an input into the simulator by providing the ability to have flexibility in choosing flight scenarios and base locations as compared to the current simulator limitations of fixed scenarios. This input generator enables proper evaluation for investment and logistic planning for military supplies and relief missions. It is also in line with Canadian military’s ability to deliver on its [defence policy](https://www.canada.ca/en/department-national-defence/corporate/reports-publications/canada-defence-policy.html) promises, which requires that there is capacity to support peace and security-  Strong, Secure, Engaged!

Strategic Airlift Input Generator uses a specified list or [common list of airports](https://ourairports.com/data/) to compare a selected configuration scenario. It calculates the shortest path results and generates a result log for every scenario that the generator passes.

## How to Compile

The following lists the step by step procedure on how to get program running:
1.  Copy or [clone repository files](https://github.com/robbarwell123/GroupB_StratAirlift.git)
2.  Ensure that program is initialized using `make clean` to remove all build artifacts;
3.  Compile by using `make app` to build the application;
4.  Test the program using `make test` to build test application;


**Note:** DEBUG can be enabled by appending `DEBUG=1` to the make command (i.e. `make DEBUG=1`)

## How to Use

The following Provide step by step guide to use the project:
1.  Ensure that user is within main directory: \GroupB_StratAirlift;
2.  Use Batch prompt rooting in the main directory; 
3.  Run program with default values using the following command: `./bin/StratAirliftInit.exe`
4.  Execute the application in the `bin` directory with `StratAirliftInit.exe`for option with user defined values;

To run the application with user defined values you need to  and one or more of the command line options.

* `-c` (Optional) Followed by the configuration file you want to use.
* `-d` (Optional) Followed by the common list of airports you want to use.
* `-o` (Optional) The output directory to place the scenario files.  Will default to `output_folder` if this option is not specified.
* `-v` (Optional) Will display the current version of the program and terminate regardless of other options specified.


## Example on Program Output
The locinfo and locations file are the output files and will be represented as below:
```
0/1 1 2 2 48.860286 2.350848 1
0/1 1 3 2 48.860286 2.350848 1
0/1 1 4 2 48.860286 2.350848 1
0/1 2 1 1 44.118014 -77.530404 1
0/1 2 3 3 33.573109 -7.589843 2
0/1 2 4 4 59.436962 24.753574 2
0/1 3 2 2 48.860286 2.350848 2
0/1 4 2 2 48.860286 2.350848 2
```
```
This is interpreted as:
Column 1 representing Time – This will always be static as “0/1”;
Column 2 representing Source Location;
Column 3 representing Destination Location;
Column 4 representing Next Location
Column 5 representing Next Latitude
Column 6 representing Next Longitude
Column 7 representing Aircraft Type
```

```
Location XML
Notes:
1.	Details about the location XML file are documented in the Strat Airlift paper located at: https://github.com/robbarwell123/SYSC5104Project/blob/master/Documentation/StratAirliftFinalPaper.pdf

<?xml version="1.0" encoding="UTF-8"?>
<coupledModel name="Locations">
	<ports>
		<port type="in" name="LOC_InputLoads" message_type="oLoad"></port>
		<port type="in" name="LOC_InputACStatus" message_type="oAircraftStatus"></port>
		<port type="in" name="LOC_InputPallets" message_type="oPallet"></port>
		<port type="in" name="LOC_InputLocInfo" message_type="oLocInfo"></port>
		<port type="out" name="LOC_outLoads" message_type="oLoad"></port>
 		<port type="out" name="LOC_outPallets" message_type="oPallet"></port>
	</ports>
	<components>
		<submodel type="atomic" name="Trenton" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="1" />
			<param type="string" name="sLocName" value="&quot;Trenton&quot;" />
			<param type="double" name="lat" value="44.118014" />
			<param type="double" name="long" value="-77.530404" />
		</submodel>
		<submodel type="atomic" name="Paris" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="2" />
			<param type="string" name="sLocName" value="&quot;Paris&quot;" />
			<param type="double" name="lat" value="48.860286" />
			<param type="double" name="long" value="2.350848" />
		</submodel>
		<submodel type="atomic" name="Casablanca" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="3" />
			<param type="string" name="sLocName" value="&quot;Casablanca&quot;" />
			<param type="double" name="lat" value="33.573109" />
			<param type="double" name="long" value="-7.589843" />
		</submodel>
		<submodel type="atomic" name="Tallin" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="4" />
			<param type="string" name="sLocName" value="&quot;Tallin&quot;" />
			<param type="double" name="lat" value="59.436962" />
			<param type="double" name="long" value="24.753574" />
		</submodel>
	</components>
	<connections>
		<eic in_port_coupled="LOC_InputLoads" submodel="Trenton" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="Trenton" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="Trenton" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="Trenton" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="Paris" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="Paris" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="Paris" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="Paris" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="Casablanca" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="Casablanca" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="Casablanca" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="Casablanca" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="Tallin" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="Tallin" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="Tallin" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="Tallin" in_port_submodel="Locations_defs::inLocInfo" />
		<eoc submodel="Trenton" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="Trenton" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="Paris" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="Paris" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="Casablanca" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="Casablanca" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="Tallin" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="Tallin" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
	</connections>
</coupledModel>
```
## Key Functions
| Function Name       | Description Type                                                                      |
| :-------------------| :------------------------------------------------------------------------------------ |
| `parse_airports`    | Function required to support reading the common airport csv list                      |
| `parse_config`      | Function required to support parsing the configuration parameters for scenario        |
| `gen_locations`     | Function required to generate random locations based on the parse airport list        |
| `find_closest`      | Function attaches the list of random locations to the closest main base               |
| `calc_shortest_path`| Function required to support the shortest path calculations using Dijsktra's algorithm|

## Feature Descriptions

* [Common Functions](#common-functions)
* [Read Config File](#read-config-file)
* [Calculate Shortest Path](#calculate-shortest-path)
* [Read Airport File](#parse-airports)

### Common Functions

The following functions support a number of functions throughout the program:
1. find_airport - This function is used to find an airport in the common airport list by ICAO ID;
2. calc_distance - This function is used to calculate the distance between two points on Earth;
3. print_state - Used in debug mode to print out the current state variable to the screen; and
4. print_paths - Used in debug mode to print the current path variable to the screen.

### Read Config File

For release 1 the configuration parameters are set to the default parameters from the requirements.  This includes the following:
* Number of scenarios: 3
* Location distribution: Even across all continents
* Number of locations: 7
* Connections: CYTR to EDDK

For release 2 the configuration parameters can be set from a configuration file.  Please see the configuration file page for details and error codes.

### Calculate Shortest Path

This feature is used to calculate the shortest path between all nodes. This
information is used by the simulator to determine the next hub to send pallets to
during the simulation. The information generated by this feature is passed to the
output. In the first release the output is displayed on the screen. In the second
release the output is written to formatted XML and text files used by the strategic
airlift simulator.

Dijkstra's algorithm will be used to calculate the shortest path between all nodes
using the adjacency matrix.

### Read Airport File

The following functions support a number of functions throughout the program:
1. get_field - This function gets each field from the airports csv file for the items Airports Struct;
2. get_continent - This function is used to get continents for each line in the csv file;
3. parse_airports - Used to generate a 2D Array of struct Airports.

## Configuration File

* [Configuration File Details](#configuration-file-details)
* [Error Codes](#error-codes)

### Configuration File Details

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

### Error Codes

* CONFIG_OK (0) - No errors, everything is parsed correctly.
* CONFIG_FILE_ERROR (-1) - File does not exist.
* CONFIG_STATE_ERROR (-2) - my_state is not set.
* CONFIG_KEY_ERROR (-3) - Unknown parameter in file.
* CONFIG_SCENARIO_ERROR (-4) - Number of scenarios is outside valid values.
* CONFIG_LOCATION_ERROR (-5) - Number of locations is outside valid values.
* CONFIG_DISTRIBUTION_ERROR (-6) - Distribution doesn't add to 1 or includes invalid continent.
* CONFIG_BASE_ERROR (-7) - Base doesn't exist in the common airport list.
* CONFIG_SET_DEFAULT_ERROR (-8) - Unable to set default values.


## Cases where program will not work properly

These requirement are to be verified to be in place. Note that The program will **NOT** produce expected result without ensuring the following:

* The airport data file must be a csv file.

* The airports csv file must follow the below named columns:
   1. Column 1 should contain the ID of the airport
   2. Column 3 should contain the type of airports i.e. the if the airport is small, heliport, closed, medium or large.
   3. Column 4 should contain the names of the airports.
   4. Column 5 should contain the latitude in degree for each airport.
   5. Column 6 should contain the longitude in degree for each airport.
   6. Column 8 should contain the Continent for each airport.
   7. Column 9 should contain the country of location of each airport.

*  Folder and sub-folder organization should be as below:
```
makefile
data/
  blank.cfg
  default.cfg
  airports.csv
include/
  main.h
  gen_locations.h
  strat_airlift_functions.h
  data_types.h
  calc_shortest_path.h
  common_functions.h
  parse_airports.h
  parse_config.h
src/
  gen_locations.c
  main.c
  calc_shortest_path.c
  find_closest.c
  common_functions.c
  parse_airports.c
  parse_config.c
test/include
  gen_locations_test.h
  strat_airlift_functions_tests.h
  find_closest_test.h
  calc_shortest_path_test.h
test/src
  gen_locations_test.c
  test_main.c
  calc_shortest_path_test.c
  find_closest_test.c
  parse_airports_test.c
  parse_config_test.c
test/data
  3A.cfg
  3B.cfg
  4.cfg
  5A.cfg
  5b.cfg
  6A.cfg
  6B.cfg
  7.cfg
  8.cfg
  9.cfg
  10.cfg
  airports_diff_sizes.csv
  airtports_known_number.csv
  blank.cfg
doc/
  doxygen_config.cfg
README.md
.gitignore
```
