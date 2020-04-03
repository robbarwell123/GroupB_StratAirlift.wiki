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