# User Documentation

**Table of Contents**

- [Introduction](#introduction)
- [How to Compile](#howtocompile)

## Introduction

Strategic Airlift Input Generator is a complementary input component to the strategic airlift simulator which is used to test Canada's Defence airlift abilities across the world using defined scenarios. It serves as an input into the simulator providing ability to have flexibility in choosing scenarios and locations as compared to the current simulator limitations of fixed scenarios. This input generator enables proper evaluation for investment and logistic planning for military supplies and relief missions. It is also in line with Canadian military’s ability to deliver on defence policy promises [Defense](https://www.canada.ca/en/department-national-defence/corporate/reports-publications/canada-defence-policy.html), which pulls information about a container image from a metadata server such as [Grafeas](https://grafeas.io/) to ensure that the image is not deployed to production unless it has passed an appropriate suite of checks. As running checks on containers during deployment is time consuming and prevents rapid rollout of changes, the checks the admission controller utilizes to verify an image is ready for production should be run at build time. Voucher does exactly that.

Strategic Airlift Input Generator was designed to be able to called from your CI/DC pipeline, after an image is built, but before that image is deployed to production. Voucher pulls the newly built image from your image registry; runs it through all of the checks that were requested, and generates attestations for every check that the image passes.

## How to Compile

* [[Software Design]]
* [[How to Compile]]
* [[How to Use]]
* [[Examples on Input and Output]]
* [[Cases that will not work]]
* [[Feature Descriptions]]
* Files
  * [[Airport Data File]]
  * [[Configuration File]]