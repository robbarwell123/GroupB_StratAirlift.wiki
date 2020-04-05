# Testing Strategy

Specific details about the testing of each feature can be found in the detailed developer documentation.  This page will only provide a broad description about the testing implementation.

* [Common Functions](#common-functions)
* [Read Config File](#read-config-file)
* [Calculate Shortest Path](#calculate-shortest-path)
* [Read Airport File](#parse-airports)

## Common Notes

1. All functions typically return 0 to indicate success and other values to indicate failure.
2. All testing is black box testing.
3. All test can be run from a single executable.

## Common Functions

Testing of common functions is assumed through other test cases.  If the common functions are incorrect it will appear as failed test cases else where.

## Read Config File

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


## Calculate Shortest Path

The following scenarios will be used to validate the calculate shortest path
function:
1. A basic scenario with a main operating base connection from Trenton Ontario
to Cologne Germany and additional locations in Nairobi Kenya, Glasgow
Scotland, and Bogota Colombia.

## Read Airport File

The following scenarios will be used to validate the function:
1. No valid airport file;
2. An airport file with different length rows; and
3. An airport file with a known number of airports including all types.