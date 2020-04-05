# Feature Details

Specific details about each feature can be found in the detailed developer documentation.  This page will only provide a broad description about the technical implementation.

* [Common Functions](#common-functions)
* [Common Structures](#common-structures)
* [Read Config File](#read-config-file)
* [Calculate Shortest Path](#calculate-shortest-path)
* [Read Airport File](#parse-airports)

## Common Notes

1. All functions typically return 0 to indicate success and other values to indicate failure.

## Common Functions

The features below are used to support many features throughout the program.
1. Standard
* struct AIRPORT* find_airport(char *id,struct AIRPORT **my_airports)
* int calc_distance(float lat1, float lon1, float lat2, float lon2)
2. Debug
* void print_state(struct STATE *my_state)
* void print_paths(struct PATH *my_paths) 

## Common Structures

Features throughout the application are supported by the following common data structures:

1. struct AIRPORT - The airport structure is used to represent the common list of airports.
2. struct STATE - The state structure is used to store the state of the generator.
3. struct PATH - The path structure is used to represent the shortest path between locations.
4. struct SIZES - The sizes structure is used to store the size of the dynamic arrays used throughout the program.

## Read Config File

int parse_config(struct AIRPORT **my_airports, char *config_file, struct STATE *my_state)

For release 1 parse_config returns the my_state variable populated with the default options from the requirement document.  config_file is ignored and any valid character array can be passed.  It assumes my_airports includes at least CYTR and EDDK.

For release 2 parse_config assumes the following pre-conditions:
1.	The configuration file shall exist and be accessible to the program;
2.	The common airport list shall be complete and include the airports required by the configuration file; 
3.	The state variable will be initialized and passed to the function; and
4.	The configuration file shall conform to the format specified in the user documentation.  

It will produce the following post-conditions:
1.	The my_state variable shall be populated with:
  *.	The default value if no parameter exists in the configuration file; or
  *.	The value specified in the configuration file.
2.	The initial distance_matrix in the my_state variable shall be correctly calculated.


## Calculate Shortest Path

int calc_shortest_path(struct STATE *my_state, struct PATH **my_paths)

When calc_shortest_path is called it is assumed the state structure has been populated with the random airports and the distance matrix has been calculated.  This function outputs my_paths.

## Read Airport File

int parse_airports(char *airport_file,struct AIRPORT** my_airports)

When parse_airports is called it creates a 2D array of struct. The function returns -1 represents an error or returns 0 if a 2D array of structs of Airports in the airports.csv file is created.