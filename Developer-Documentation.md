# Developer Documentation

**Table of Contents**

- [Software Overview](#software-overview)
- [Design Requirements](#design-requirements)
- [Program Flowchart Process](#program-flowchart-process)
- [Coding Language and Convention](#coding-language-and-convention)
- [Feature Description and Details](#feature-description-and-details)
- [Function Input and Output](#Function-input-and-output)
- [Example on Program Output](#examples-on-program-output)
- [Testing Strategy](#testing-strategy)
- [File Organization](#file-organization)


#  Software Overview

### Existing Method

In 2019 the strategic airlift simulator was developed to explore questions raised as part of Canada’s current defense policy: Strong, Secure, Engaged. The focus of these questions revolve around the Canadian military’s ability to deliver on promises specified on Page 81 of the defense policy. The main question currently being explored is “does Canada have enough strategic airlift capability to deliver on the promises specified on page 81 of Strong, Secure, Engaged?”. This initial development was focused on refining the model and implementing it in the Cadmium simulator. The strategic airlift simulation package allows for automatic input of configuration files; however, the simulator was only tested using defined scenarios with known end states. To further research on the strategic airlift problem requires exploration of many possible scenarios. Additionally, a future paper is envisioned to use the automatic generation of many scenarios to explore the experimental frame management problem. This paper will focus on generating the volume of scenarios required to explore the problem, while the future paper will look further into the experimental frame management problem itself. 

### Proposed Solution

A strategic airlift input generator will be developed to address this deficiency by being able to create scenarios automatically as defined by the user through a configuration file. The configuration file will specify the initial state of the generator, the number of locations the user wants to generate, connections to main logistic bases and the number of scenarios to generate. Further details about the initial state are captured in the requirements section. It will output scenario configuration files which the strategic airlift simulator can use to run simulations. Each scenario starts with a set of main logistical supply bases which are connected through existing flight paths. For example, there might be two locations, one in Trenton Ontario and the other in Cologne Germany which are connected. The generator will then add in random airports and connect them to the closest main logistical supply base. The result of this will be a graph that denotes the supply chain between Canada and operations around the globe for a given scenario. This software will be focused solely on the input generator as the strategic airlift simulator already exists and is out of scope for this project. 

#  Design Requirements

1. Use a common list of airports on the internet to validate the generator‘s initial main logistics bases and select random airports for use in a scenario. Recommended source: https://ourairports.com/data/.
   1. This list needs to be filtered to only include airports suitable for CC130 Hercules and CC-117 Globemaster operations. In the recommended source this is defined as airports of type medium and large.
   2. The initial main logistics bases will be specified by ICAO airport code and associated airport information will be imported from the common list of airports. This list will also be used to validate the airport exists. If the airport is not found the program will exit with an error.
2. Produce a random list of locations based on the common list of filtered airports combined with the generator initial state.
3. Attach the list of generated locations to the closest main logistics base to form the final graph. Each main logistics base can be connected to any number of locations including other main logistics bases for redundancy.
4. Calculate the shortest path between all nodes in the final graph and display the output of the shortest path between each location.
5. Allow the user to set the generator initial state in a configuration file. This will also be used to define the initial state. For the first release the default values will be used as the static initial generator state.
   1. The number of locations the user wants to generate along with the statistical distribution by continent;
      1. All distributions shall add to 1.0. The default is even distribution across all continents.
      2. The minimum number of generated locations is 1 and the maximum is 100. The default is 7.
   2. The initial state of main logistics bases; and
      1. The user can define any combination of valid airports from the common list as main logistics bases.
      2. The default main logistics base list is CYTR (Trenton, Ontario) to EDDK (Cologne Germany)
   3. The number of scenarios the user wants generated.
      1. The minimum number of scenarios to generate is 1 and the maximum is 10 000. The default is 3.
   4. All configuration inputs will be validated.
6. Produce formatted output files to use as the inputs for the strategic airlift simulator. It will include an XML file describing the scenario and a text file describing the initial state for each scenario iteration.
7. Develop further integration test cases to make sure the scenario generator functions correctly. The first release will be focused on unit testing and ensuring the process works with a single static initial state. Further tests will be required to cover the breath of initial state combinations.

### Release Schedule

The software was developed and released in two versions. The first version focused
on implementing the core features and the second version focused on flexible
configuration and formatted outputs.

The first version included requirements 1, 2, 3, and 4 from the list above. The
generator initial state remained static and always produced a single scenario with 6
locations attached to an initial state of Trenton Ontario connected to Cologne Germany.

The second version included requirements 5, 6, and 7 from the list above.

# Program Flowchart Process

The following chart depicts the flow of the program.  Please note the following:
1.	Features in release 1 are identified by a solid black line around the feature.  Features in release 2 are identified by a dashed blue line around the feature.
2.	The group member responsible for a feature is listed in brackets below the feature name on the flow chart.
3.	The main function of the feature is noted in square brackets and matches the function descriptions in the sections following the flowchart.

![flowchart](https://user-images.githubusercontent.com/32127942/78173027-0c77a100-7425-11ea-83cc-d764f6a65ef9.JPG)

The program will start with the main function which takes command line arguments and carries out error checking. The common airport file will be read and filtered to categories that support the Hercules and Globemaster aircrafts. This list will be further sent as an input for the random location generation. The locations generated will be mapped to the existing supply base (node) locations from the set scenario which is in the configuration file. The shortest path will be calculated between the locations generated and the supply bases (nodes) and its result will be an output file for the strategic airlift simulator.


# Coding Language and Convention

This program was developed using C-language, designed to be compiled using a relatively straightforward compiler to provide low-level access to memory and minimal runtime support.

The coding conventions used in this project were initially specified by Prof Ruiz of SYSC5709 at Carleton University as part of the project requirements and extended with additional requirements by the project team members.

* [Convention Defined by Project Requirements](#convention-defined-by-project-requirements)
* [Convention Extended by Project Team](#convention-extended-by-project-team)
* [Doxygen](#doxygen)

### Convention Defined by Project Requirements

1. Variables and function names:
   1. All variable and function names shall use snake style (i.e. lower-case letters, numbers, and underscores).
   2. Names should be self-explanatory.
   3. Example: `int size_array.`
2. Constants:
 1. All constant names shall use capital letters with "_" separator.
 2. Example: `int SIZE`, `#define PI 3.14`
3. Indentation shall use 4 spaces and not tabs.
4. If statements:
   1. Always use curly brackets, even if there is only 1 statement.
   2. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column where the if begins.  Example:
```
if (value == 1) {
    value = 2;
}
```
5. Place constants on the right hand side (RHS) in equality/inequality checks. Example: `value == 1`
6. Order of function parameters shall be: Inputs, Inputs & Outputs, Outputs.
7. Lines should be less than 80 characters (approx. and indentation does not count towards the 80 characters)
8. File names:
   1. Use the .h extension for header files.
   2. Use the .c for source files.
   3. The names of files shall be lowercase without spaces to avoid OS conflicts.
9. Avoid using global variables.
10. Looping
    1. Use the simplest and more readable form.
    2. Always use curly brackets, even if there's only 1 statement.
    3. Start curly bracket at the end of the first line. The ending curly bracket should go on a new line in the same column as the first letter of the starting curly bracket.
11. Nesting: following the same criteria as open and close brackets for if statements and loops.
12. Soft-Coding preferred over Hard-Coding.
13. All files shall have header guards
```
#ifndef __MY_HEADER__
#define __MY_HEADER__
...
#endif // __ MY_HEADER__
```
14. Every file shall include all required headers.
15. Use 0 for integers, 0.0 for reals, NULL for pointers, and '\0' for chars.

### Convention Extended by Project Team
   Files shall use unix line endings.

### Doxygen
Doxygen comments shall start with /**


# Feature Description and Details

## Feature Description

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

## Feature Details
This covers a broad description detail about the technical implementation.

* [Common Functions](#common-functions)
* [Common Structures](#common-structures)
* [Read Config File](#read-config-file)
* [Calculate Shortest Path](#calculate-shortest-path)
* [Read Airport File](#parse-airports)

All functions typically return 0 to indicate success and other values to indicate failure.

### Common Functions

The features below are used to support many features throughout the program.
1. Standard
* struct AIRPORT* find_airport(char *id,struct AIRPORT **my_airports)
* int calc_distance(float lat1, float lon1, float lat2, float lon2)
2. Debug
* void print_state(struct STATE *my_state)
* void print_paths(struct PATH *my_paths) 

### Common Structures

Features throughout the application are supported by the following common data structures:

1. struct AIRPORT - The airport structure is used to represent the common list of airports.
2. struct STATE - The state structure is used to store the state of the generator.
3. struct PATH - The path structure is used to represent the shortest path between locations.
4. struct SIZES - The sizes structure is used to store the size of the dynamic arrays used throughout the program.

### Read Config File

int parse_config(struct AIRPORT **my_airports, char *config_file, struct STATE *my_state)

For release 1 parse_config returns the my_state variable populated with the default options from the requirement document.  config_file is ignored and any valid character array can be passed.  It assumes my_airports includes at least CYTR and EDDK.

For release 2 parse_config assumes the following pre-conditions:
1.	The configuration file shall exist and be accessible to the program;
2.	The common airport list shall be complete and include the airports required by the configuration file; 
3.	The state variable will be initialized and passed to the function; and
4.	The configuration file shall conform to the format specified in the user documentation.  

It will produce the following post-conditions:
1.	The my_state variable shall be populated with:
  a.	The default value if no parameter exists in the configuration file; or
  b.	The value specified in the configuration file.
2.	The initial distance_matrix in the my_state variable shall be correctly calculated.

### Calculate Shortest Path

int calc_shortest_path(struct STATE *my_state, struct PATH **my_paths)

When calc_shortest_path is called it is assumed the state structure has been populated with the random airports and the distance matrix has been calculated.  This function outputs my_paths.

### Read Airport File

int parse_airports(char *airport_file,struct AIRPORT** my_airports)

When parse_airports is called it creates a 2D array of struct. The function returns -1 represents an error or returns 0 if a 2D array of structs of Airports in the airports.csv file is created.


# Function Input and Output

| Function Name       | Description Type                                                  |
| :-------------------| :-----------------------------------------------------------------|
| `parse_airports`    | reads the common airport csv list                                 | 
| `parse_config`      | parses the configuration parameters for scenario                  |
| `gen_locations`     | generate random locations based on the parse airport list         |
| `find_closest`      | attaches the list of random locations to the closest main base    |
| `calc_shortest_path`| supports the shortest path calculations using Dijsktra's algorithm|

INPUT FUNCTIONS:
The program inputs are:
[Airport File](#airport-data-file) and [Configuration File](#configuration-file-details)

OUTPUT FUNCTIONS: 
The program output are: **locinfo** and **locations** files with sample results in [Example on Program Output](#examples-on-program-output) section

## Airport File

The following below are the needed requirements for the airport data file in order the run our code effectively.

1. The airport data file must be a csv file.

2. The airports csv file should have the named columns:
   1. Column 1 should contain the ID of the airport
   2. Column 3 should contain the type of airports i.e. the if the airport is small, heliport, closed, medium or large.
   3. Column 4 should contain the names of the airports.
   4. Names should be self-explanatory.
   5. Column 5 should contain the latitude in degree for each airport.
   6. Column 6 should contain the longitude in degree for each airport.
   7. Column 8 should contain the Continent for each airport.
   8. Column 9 should contain the country of location of each airport.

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

# Example on Program Output

The **locinfo** and **locations** files are the output files and will be represented as below:
```
0/1 0 1 1 50.86590 7.14274 1
0/1 0 2 1 50.86590 7.14274 2
0/1 0 3 1 50.86590 7.14274 2
0/1 0 4 4 4.70159 -74.14690 2
0/1 1 0 0 44.11890 -77.52810 1
0/1 1 2 2 55.87190 -4.43306 2
0/1 1 3 3 -1.31924 36.92780 2
0/1 1 4 0 44.11890 -77.52810 2
0/1 2 0 1 50.86590 7.14274 2
0/1 2 1 1 50.86590 7.14274 2
0/1 2 3 1 50.86590 7.14274 2
0/1 2 4 1 50.86590 7.14274 2
0/1 3 0 1 50.86590 7.14274 2
0/1 3 1 1 50.86590 7.14274 2
0/1 3 2 1 50.86590 7.14274 2
0/1 3 4 1 50.86590 7.14274 2
0/1 4 0 0 44.11890 -77.52810 2
0/1 4 1 0 44.11890 -77.52810 2
0/1 4 2 0 44.11890 -77.52810 2
0/1 4 3 0 44.11890 -77.52810 2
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
		<submodel type="atomic" name="CYTR" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="0" />
			<param type="string" name="sLocName" value="&quot;CFB Trenton&quot;" />
			<param type="double" name="lat" value="44.1189003" />
			<param type="double" name="long" value="-77.52809906" />
		</submodel>
		<submodel type="atomic" name="EDDK" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="1" />
			<param type="string" name="sLocName" value="&quot;Cologne Bonn Airport&quot;" />
			<param type="double" name="lat" value="50.86589813" />
			<param type="double" name="long" value="7.142739773" />
		</submodel>
		<submodel type="atomic" name="EGPF" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="2" />
			<param type="string" name="sLocName" value="&quot;Glasgow International Airport&quot;" />
			<param type="double" name="lat" value="55.871899" />
			<param type="double" name="long" value="-4.43306" />
		</submodel>
		<submodel type="atomic" name="HKJK" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="3" />
			<param type="string" name="sLocName" value="&quot;Jomo Kenyatta International Airport&quot;" />
			<param type="double" name="lat" value="-1.319239974" />
			<param type="double" name="long" value="36.92779922" />
		</submodel>
		<submodel type="atomic" name="SKBO" class_name="Location" xml_implementation="Location.devs">
			<param type="int" name="iLocID" value="4" />
			<param type="string" name="sLocName" value="&quot;El Dorado International Airport&quot;" />
			<param type="double" name="lat" value="4.70159" />
			<param type="double" name="long" value="-74.1469" />
		</submodel>
	</components>
	<connections>
		<eic in_port_coupled="LOC_InputLoads" submodel="CYTR" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="CYTR" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="CYTR" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="CYTR" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="EDDK" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="EDDK" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="EDDK" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="EDDK" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="EGPF" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="EGPF" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="EGPF" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="EGPF" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="HKJK" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="HKJK" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="HKJK" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="HKJK" in_port_submodel="Locations_defs::inLocInfo" />
		<eic in_port_coupled="LOC_InputLoads" submodel="SKBO" in_port_submodel="Locations_defs::inLoads" />
		<eic in_port_coupled="LOC_InputACStatus" submodel="SKBO" in_port_submodel="Locations_defs::inACStatus" />
		<eic in_port_coupled="LOC_InputPallets" submodel="SKBO" in_port_submodel="Locations_defs::inPallets" />
		<eic in_port_coupled="LOC_InputLocInfo" submodel="SKBO" in_port_submodel="Locations_defs::inLocInfo" />
		<eoc submodel="CYTR" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="CYTR" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="EDDK" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="EDDK" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="EGPF" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="EGPF" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="HKJK" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="HKJK" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
		<eoc submodel="SKBO" out_port_submodel="Locations_defs::outLoads" out_port_coupled="LOC_outLoads" />		
		<eoc submodel="SKBO" out_port_submodel="Locations_defs::outPallets" out_port_coupled="LOC_outPallets" />		
	</connections>
</coupledModel>
```

# Testing Strategy

This covers description about the testing implementation.

* [Common Functions](#common-functions)
* [Read Config File](#read-config-file)
* [Calculate Shortest Path](#calculate-shortest-path)
* [Main File](#main-file)
* [Generate Locations](#generate-locations)
* [Read Airport File](#parse-airports)
* [Find Closest](#find-closest)

### Common Notes

1. All functions typically return 0 to indicate success and other values to indicate failure.
2. All testing is black box testing.
3. All test can be run from a single executable.

### Common Functions

Testing of common functions is assumed through other test cases.  If the common functions are incorrect it will appear as failed test cases else where.

### Read Config File

For release 1 no testing of parse_config was conducted since it only returns a hard coded data structure.

For release 2 black box testing will be used to conduct the following tests using the common airport list from [https://ourairports.com/data/](https://ourairports.com/data/).

Details about configuration file format and error codes can be found at [[Configuration File]].

1.	Test 1 – Configuration file doesn’t exist
The function will be called with a configuration file that doesn’t exist.  Expect the function to return a CONFIG_FILE_ERROR error code.

2.	Test 2 – my_state not NULL
The function will be called with the my_state variable not initialized to NULL.  Expect the function to return a CONFIG_STATE_ERROR error code.

3.	Test 3 – Invalid parameter / value pair
The function will be called with a configuration file that includes invalid parameter / value pairs.  The two cases which will be tested are 3A - a parameter that doesn’t exist (“dummy_param”) and 3B - a value without a parameter (“:dummy_value”).  Expect the function to return a CONFIG_KEY_ERROR error code for both cases.

4.	Test 4 – Blank line
The function will be called with a configuration file that includes a blank line.  Expect the function to return a CONFIG_KEY_ERROR error code.

5.	Test 5 – Invalid number_of_scenarios
The function will be called with a configuration file that includes 5A - a word for number_of_scenarios and 5B - a value outside the expected range (15 000).  Expect the function to return a CONFIG_SCENARIO_ERROR error code for both cases.

6.	Test 6 – Invalid number_of_locations
The function will be called with a configuration file that includes 6A - a word for number_of_locations and 6B - a value outside the expected range (200).  Expect the function to return a CONFIG_LOCATION_ERROR error code for both cases.

7.	Test 7 – Invalid location_distribution continent code
The function will be called with an invalid continent code (“DC”).  Expect the function to return a CONFIG_DISTRIBUTION_ERROR error code.

8.	Test 8 – Invalid location_distribution sum
The function will be called with a distribution that adds to 0.7.  Expect the function to return a CONFIG_DISTRIBUTION_ERROR error code.

9.	Test 9 – Invalid connections list
The function will be called with invalid airport connections (“CYTR:DUMMYICAO”).  Expect the function to return a CONFIG_BASE_ERROR error code.

10.	Test 10 – Valid config file
The function will be called with a valid configuration file and a check will be done to ensure my_state reflects the known configuration file.  This includes ensure the distance_matrix is correctly calculated.

11.	Test 11 – Default values
The function will be called with a blank configuration file and a check will be done to ensure my_state reflects the known default configuration.


### Calculate Shortest Path

The following scenarios will be used to validate the calculate shortest path
function:
1. A basic scenario with a main operating base connection from Trenton Ontario
to Cologne Germany and additional locations in Nairobi Kenya, Glasgow
Scotland, and Bogota Colombia.

### Main file

Unit testing of main is completed manually by calling the function with different command line options.
The following are valid command line arguments:
```
 * Used by flags 
 * -c for users to specify the config file
 * -d for users to specify the common airport file
 * -o for users to specify the output directory
 * -v for users to display the program version
``` 
main function return 0 if the application executed successfully. Any other number if their was an error.

### Generate Locations

gen_locations returns value 0 to represent successfully generating airports and any other value represents an error.

Black box testing will be used in examining functionality
1. Function gen_locations will be called specifying 5 locations.  Expect gen_locations to fail where there are not enough locations for the continents. Function will succeed when location to generate is 7 or more
2. Function gen_locations will be called with my_airports variable that is not populated with enough airports per continent. Expect gen_locations to return NULL. Function will succeed when airport list is populated with at least 7 airports 
3. Function call with gen_locations with test_dup. Expect gen_locations to fail where there are duplicate locations in array. Function to succeed where airport ID values are none duplicated.


### Read Airport File

parse_airport reads the airport list from the common airport list file. It returns value 0 to represent successfully parsing the airport file and -1 represents an error.

The following scenarios will be used to validate the function:
1. No valid airport file;
2. An airport file with different length rows; and
3. An airport file with a known number of airports including all types.

### Find Closest
find_closest attaches the list of random locations to the closest main base. It returns value 0 to represent successfully generating the distance matrix and any other value represents an error. Black box testing is used per below:

1. The configuration file should exist and the AIRPORT structure should be populated
with the common airports then the testcase pass else it fails.
2. The my_state variable should not be null, all the variables inside the structure
should be assigned else the testcase fails.
3. The distance_matrix should be populated correctly, the output adjacency matrix
should match the expected output then the function returns 0, then the testcase will
pass.
4. If the distance matrix is not equal to the expected output then the function returns -1
and the testcase fails.
5. The calc_distance function which is called inside the find closest should be able to
calculate the distance between source and destination airport. It is compared with the
known values if its equal to the expected output the testcase will pass else it fails.


# File Organization

Folder and sub-folder organization should be within directory as below:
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

