# User Documentation

**Table of Contents**

- [Introduction](#introduction)
- [How to Compile](#how-to-compile)
- [How to Use](#how-to-use)
- [Examples on Input and Output](#examples-on-input-and-output)
- [Cases that will not work](#cases-that-will-not-work)

## Introduction

Strategic Airlift Input Generator is a complementary input component to the strategic airlift simulator which is used to test Canada's Defence airlifting abilities across the world using defined scenarios. It serves as an input into the simulator by providing the ability to have flexibility in choosing flight scenarios and base locations as compared to the current simulator limitations of fixed scenarios. This input generator enables proper evaluation for investment and logistic planning for military supplies and relief missions. It is also in line with Canadian military’s ability to deliver on its [defence policy](https://www.canada.ca/en/department-national-defence/corporate/reports-publications/canada-defence-policy.html) promises, which requires that there is capacity to support peace and security-  Strong, Secure, Engaged!

Strategic Airlift Input Generator uses a specified list or [common list of airports](https://ourairports.com/data/) to compare a selected configuration scenario. It calculates the shortest path results and generates a result log for every scenario that the generator passes.

## How to Compile

The following lists the step by step procedure on how to get program running:
1. Copy or [clone repository files](https://github.com/robbarwell123/GroupB_StratAirlift.wiki.git)
2. Ensure that program is initialized using `make clean` to remove all build artifacts;
3. Compile by using `make app` to build the application;
4. Test the program using `make test` to build test application;


**Note:** DEBUG can be enabled by appending `DEBUG=1` to the make command (i.e. `make DEBUG=1`)

### Run Application

The application can be run with default values using the following command: `./bin/StratAirliftInit.exe`.

To run the application with user defined values you need to execute the application in the `bin` directory with `StratAirliftInit.exe` and one or more of the command line options.

* `-c` (Optional) Followed by the configuration file you want to use.
* `-d` (Optional) Followed by the common list of airports you want to use.
* `-o` (Optional) The output directory to place the scenario files.  Will default to `output_folder` if this option is not specified.
* `-v` (Optional) Will display the current version of the program and terminate regardless of other options specified.

Additional details can be found in the [user documentation](https://github.com/robbarwell123/GroupB_StratAirlift/wiki).

### Test Application

Use `./bin/StratAirliftInit_Test.exe` to run all tests.  The results are displayed to stdout.  If you want to save the results to a file append "`> results.txt`" to the command.




## How to Use

The following Provide step by step guide to use the project:

    Locate file name XX within folder YY;
    XX;
    XX;
    XX;
## Examples on Input and Output

| Function Name| Description Type with example                                                    |
| :--------    | :---------------------------------------------------------------------------- |
| `diy`        | Input -  (Accepting Integer values ranging from...Example, 2)                 |
| `nobody`     | Output - (Accepting Integer values that are multiples of 7m...Example, 2)     |

Below is screen shot of output
 
![Output capture](/assets/images/tux.png)

## Cases that will not work





* [[Feature Descriptions]]
* Files
  * [[Airport Data File]]
  * [[Configuration File]]