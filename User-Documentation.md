# User Documentation

**Table of Contents**

- [Introduction](#introduction)
- [How to Compile](#how-to-compile)
- [How to Use](#how-to-use)
- [Example on Program Output](#examples-on-program-output)
- [Key Functions](#key-functions)
- [Cases where program will not work](#cases-where-program-will-not-work)

## Introduction

Strategic Airlift Input Generator is a complementary input component to the strategic airlift simulator which is used to test Canada's Defence airlifting abilities across the world using defined scenarios. It serves as an input into the simulator by providing the ability to have flexibility in choosing flight scenarios and base locations as compared to the current simulator limitations of fixed scenarios. This input generator enables proper evaluation for investment and logistic planning for military supplies and relief missions. It is also in line with Canadian military’s ability to deliver on its [defence policy](https://www.canada.ca/en/department-national-defence/corporate/reports-publications/canada-defence-policy.html) promises, which requires that there is capacity to support peace and security-  Strong, Secure, Engaged!

Strategic Airlift Input Generator uses a specified list or [common list of airports](https://ourairports.com/data/) to compare a selected configuration scenario. It calculates the shortest path results and generates a result log for every scenario that the generator passes.

## How to Compile

The following lists the step by step procedure on how to get program running:
1.  Copy or [clone repository files](https://github.com/robbarwell123/GroupB_StratAirlift.wiki.git)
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
The shortest path is the output file and will be represented as below:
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
## Key Functions
| Function Name       | Description Type                                                                      |
| :-------------------| :------------------------------------------------------------------------------------ |
| `parse_airports`    | Function required to support reading the common airport csv list                      |
| `parse_config`      | Function required to support parsing the configuration parameters for scenario        |
| `gen_locations`     | Function required to generate random locations based on the parse airport list        |
| `find_closest`      | Function attaches the list of random locations to the closest main base               |
| `calc_shortest_path`| Function required to support the shortest path calculations using Dijsktra's algorithm|


## Cases that will not work (Work in progress)





* [[Feature Descriptions]]
* Files
  * [[Airport Data File]]
  * [[Configuration File]]