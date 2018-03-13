
***
# 1. INTRODUCTION
## 1.1 Version Control

Version No
Description Of Changes
Date
1.0
First Version
13 / 03 / 2018
Table 1: Versions
## 1.2 Overview

Network stability, network segmentation, vpn-client configuration, daemon stability and stability of webservices will be tested first. Then, container behaviors after exploiting the vulnerabilities will be tested.

## 1.3 Scope

This document consists of test plan, test design specifications, and test cases at the end.

# 2. FEATURES TO BE TESTED

There are two important parts in this system, network stability and stability of runing services on the containers.

## 2.1 Network Stability

User must be able to successfully connect hosted containers and network rules that are applied on the system should not be bypassed. Network connections and restrictions must be validated.

## 2.2 Daemon and Webservice Stability

Daemons and webservices must be running properly and after exploiting these services they shouldnt effect otrher services and server.

# 3. FEATURES NOT TO BE TESTED

Command line interface is enough to operate on server thus graphical user interface related things are not need to be checked. Additionally, because we dont have enough testers we cant measure how much network load our server can handle.

# 4. ITEM PASS/FAIL CRITERIA

## 4.1 Exit Criteria

* %100 of the test cases are executed

* All high priority test cases passed.

# 5. TEST DESIGN SPECIFICATIONS

## 5.1 Network Stability, Daemon and Webservice Stability Test Cases

### 5.1.1 General Network Stability Test Cases
| Test C. ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| NS_01 | 3.1 | High | Container on the server could be accessible trough VPN connection. |
| NS_02 | 3.1 | High | Only Machine1 can be publicly accessible. |
| NS_03 | 3.1 | High | Lab will consist of two subnetworks connected between  Machine2 and Machine 3. |
| NS_04 | 3.1 | High | Machine3 can only be accessible from Machine2. |

### 5.1.2 Machine1 Configuration Test Cases
| Test C. ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| M1_01 | 3.1.1 | High | Apache, MySQL and PHP services must be installed and running on the container. |
| M1_02 | 3.1.1 | High | Hosted Web-site must be under path: /var/www/html |
| M1_03 | 3.1.1 | High | There will be no input sanitizers on login page. |
| M1_04 | 3.1.1 | High | Back-end must be configured to be vulnerable for SQLi |
| M1_05 | 3.1.1 | High | SSH daemon must be served on Ipv6 |
| M1_06 | 3.1.1 | High | Buffer-overflow vulnerable C code must be compiled and source must be deleted. |
| M1_07 | 3.1.1 | Medium | Information about Machine2 can be accessible after gaining root privileged shell. |

### 5.1.3 Machine2 Configuration Test Cases
| Test C. ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| M2_01 | 3.1.2 | High | Container must be hosting a FTP service remotely. |
| M2_01 | 3.1.2 | High | FTP configuration must allow anonymous login access. |
| M2_01 | 3.1.2 | High | Vulnerable bash script running cronjob must be set to run once in a minute. |
| M2_01 | 3.1.2 | Medium | Information about Machine3 can be accessible after gainin root privileged shell. |

### 5.1.4 Machine3 Configuration Test Cases
| Test C. ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| M3_01 | 3.1.3 | High | Port knocking service must be running. |
| M3_01 | 3.1.3 | High | LAMP server must be running |
| M3_01 | 3.1.3 | High | Files are being hosted from web-root directory. |
| M3_01 | 3.1.3 | High | Remote code execution must be allowed by removing input sanitization from website back-end. |
| M3_01 | 3.1.3 | High | Existing text editor version must be vulnerable to shell escape attack. |
| M3_01 | 3.1.3 | Medium | Information about Machine4 can be accessible after gainin root privileged shell. |

### 5.1.5 Machine4 Configuration Test Cases
| Test C. ID | Requirements | Priority | Scenario Description |
|---|---|---|---|
| M4_01 | 3.1.4 | High | SSH service must be running. |
| M4_01 | 3.1.4 | High | RPC-Bind Port Mapper service mast be running. |
| M4_01 | 3.1.4 | High | NFS Share can be examined in User computer. |
| M4_01 | 3.1.4 | High | Simple Bash script file must be created. |