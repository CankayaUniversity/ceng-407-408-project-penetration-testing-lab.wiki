1. INTRODUCTION
1.1 Version Control

Version No
Description Of Changes
Date
1.0
First Version
13 / 03 / 2018
Table 1: Versions
1.2 Overview

Network stability, network segmentation, vpn-client configuration, daemon stability and stability of webservices will be tested first. Then, container behaviors after exploiting the vulnerabilities will be tested.

1.3 Scope

This document consists of test plan, test cases and a glossary at the end.

2. FEATURES TO BE TESTED

There are two important parts in this system, network stability and stability of runing services on the containers.

2.1 Network Stability

User must be able to successfully connect hosted containers and network rules that are applied on the system should not be bypassed. Network connections and restrictions must be validated.

2.2 Daemon and Webservice Stability

Daemons and webservices must be running properly and after exploiting these services they shouldnt effect otrher services and server.

3. FEATURES NOT TO BE TESTED

Command line interface is enough to operate on server thus graphical user interface related things are not need to be checked. Additionally, because we dont have enough testers we cant measure how much network load our server can handle.

4. ITEM PASS/FAIL CRITERIA

4.1 Exit Criteria

%100 of the test cases are executed

All high priority test cases passed.

5. ReFERENCES

6. TEST DESIGN SPECIFICATIONS

6.1 Network Stability Test Cases


Test C. ID
Requirements
Priority
Scenario Description





6.2 Daemon and Webservice Stability Test Cases

6.3




User must be able to successfully connect hosted containers and network rules that are applied on the system should not be bypassed. Network connections and restrictions must be validated.

2.2 Daemon and Webservice Stability

Daemons and webservices must be running properly and after exploiting these services they shouldnt effect otrher services and server.