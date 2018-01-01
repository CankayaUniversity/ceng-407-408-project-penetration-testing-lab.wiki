# **Software Design Document For Story Driven, Platform and Hardware Independent Cyber Security Training Environment**

## Çankaya University Faculty of Engineering
## Computer Engineering Department

Prepared by:

Sina Barış AYDIN – 201411007  
Altuğ BOZKURT – 201311010  
Utku TORAMAN – 201411061 

01/01/2018

### Contents

1. Introduction  
1.1 Purpose  
1.2 Scope  
1.3 Overview  
1.4 Reference Material  
1.5 Definitions and Acronyms  
2. System Overview  
3. System Architecture  
4. Data Design  
5. Component Design  
6. Human Interface Design  
7. Requirements Matrix  
8. Appendices  

### 1. Introduction

#### 1.1 Purpose

This software design document describes the architecture and system design of Story Driven, Platform and Hardware Independent Cyber Security Training Environment. This project aims to create a cross-platform environment to learn and practice penetration testing skills with engaging storylines, while taking community feedback every step of the way to increase usability of the machines and increase the educational value. The intended audience is people who want to know what real penetration testing is like, novices who want to improve and experts looking for fun challenges.

#### 1.2 Scope

The way we have chosen to create this training is environment is by arranging a network of intentionally misconfigured computers using LXC and LXD containers hosted on the cloud. This provides the following benefits:
  
* easy for developers to configure computers  
* no specific hardware or operating system requirements  
* scalability

In addition, creating a realistic network within the containers mimicking real world networks and amalgamating these pre-configured vulnerable-on-purpose computers with a storyline builds up more motivation for people to learn cyber security and increase training efficiency. Lastly, deliberately chosen vulnerabilities will be from all possible subdomains to show beginners what cyber security is like.