# **Software Requirements Specification For Story Driven, Platform and Hardware Independent Cyber Security Training Environment**

## Çankaya University Faculty of Engineering
## Computer Engineering Department

Prepared by:

Sina Barış AYDIN – 201411007  
Altuğ BOZKURT – 201311010  
Utku TORAMAN – 201411061  

8/12/2017

### Contents
[[1. Introduction |### 1. Introduction]] 
1. Introduction
1.1 Purpose  
1.2 Intended Audience and Reading Suggestions  
1.3 Product Scope  
2. Overall Description  
2.1 Product Perspective  
2.2 User Classes and Characteristics  
2.3 Operating Environment  
2.4 Design and Implementation Constraints  
2.5 User Documentation  
2.6 Assumptions and Dependencies  
3. External Interface Requirements  
3.1 User Interface Requirements  
3.2 Hardware Interfaces  
3.3 Software Interfaces  
4. System Features  
4.1 Configuration of vulnerabilities and exploit path of Computer  
4.2 Configuration of vulnerabilities and exploit path of Computer  
4.3 Configuration of vulnerabilities and exploit path of Computer  
4.4 Configuration of vulnerabilities and exploit path of Computer  
5. Other Nonfunctional Requirements    
5.1 Performance Requirement  
6. Appendix A: Glossary   
7. Appendix B: To Be Determined List

    
### 1. Introduction

#### 1.1 Purpose

Today, cyber security has become an internationally critical issue. As a result, many countries have concentrated on training cyber security professionals and in attempts to encourage people for this training, are organizing hackathons and capture the flag (CTF) competitions. These competitions run on servers and virtual machines that are specifically configured for this purpose.  This project aims to create a cross-platform environment to learn and practice penetration testing skills with engaging storylines, while taking community feedback every step of the way to increase usability of the machines and increase the educational value.

#### 1.2 Intended Audience and Reading Suggestions

Since this project is about intentionally configuring computers or applications running on them with vulnerabilities, functional requirements of this project are explained in a way different than using use case, class or functional diagrams. This is because the product itself is not just software, but a whole computer system. Instead of diagrams, vulnerabilities and predicted exploitation paths are clearly explained to help configuration methods be understood adequately.  
In the system features part, vulnerabilities and exploitation paths of four connected computers in the training environment is explained in four parts [TBD: 1]. These parts include step by step explanations of vulnerabilities for developers and exploitation paths that users need to follow in order to gain access to the next computer in the network.

#### 1.3 Product Scope

Cyber security is a domain that is constantly being renewed and has many subdomains like cryptography, forensics, reverse engineering, mobile and networking. In order to be an expert in cyber security, all latest topics need to be followed and all of its subdomains must be fully known. Therefore, it is crucial to start learning early. Vulnerabilities are very diverse and they are spread very wide. Some of them depend on the operating system, some of them depend on older versions of some software, so it is difficult to create a training simulation environment in a single platform for penetration testing students.  
One way to create such a training environment is to set-up pre-configured real servers, but this is expensive. Another way is to use virtual machines, and an alternative to virtual machines are Docker Containers. The goal of this project is to create this training environment using Docker containers in order to:  
* make it easier for developers to configure computers  
* make it easier for users via the hardware and operating system independence of Docker  
* make it cheaper than real servers  

In addition, creating a realistic network within the containers mimicking real world networks and amalgamating these pre-configured vulnerable-on-purpose computers with a storyline builds up more motivation for people to learn cyber security and increase training efficiency. Lastly, deliberately chosen vulnerabilities will be from all possible subdomains to show beginners what cyber security is like.

### 2. Overall Description

#### 2.1 Product Perspective

Currently, penetration testing labs already exist. The innovation in this project is using Docker containers instead of real servers or virtual machines. This project will consist of pre-configured Docker containers to simulate a network with two computers with different vulnerabilities. Firstly, machines with vulnerabilities will be configured, then they will be committed and pushed to Docker hub. Later, users need to install Docker on their machine to download our story driven virtual penetration testing laboratory and start their training from the first computer in that network. Every computer has its own scenario to gather information about the vulnerability to proceed and connect to the next computer in the network.

#### 2.2 User Classes and Characteristics

There are two user classes in this project, and they are standard user and admin. Anyone who has installed Docker can download our container and use this training environment, however this project is especially aimed at people who want to train in cyber security. Thus, in order to proceed in their training, the users of our lab need to be experienced in exploits and must have a base networking knowledge at the very least. Also, the admins have to know the entire topic for every machine in order to configure them. Since, users will be working on pre-configured machines there will be no interaction between the admins and standard users.
	
#### 2.3 Operating Environment

Since lab to be created is a Docker container, it is operating system and hardware independent.

#### 2.4 Design and Implementation Constraints

Docker provides a free Community Edition but in order to host a container online from Docker cloud, a 5$ payment is 
necessary.

#### 2.5 User Documentation

This is a link to a tutorial for Docker installation: https://docs.docker.com/engine/installation/  
And for other Docker documents: https://docs.docker.com/

#### 2.6 Assumptions and Dependencies

The only dependency is Docker.
 
### 3. External Interface Requirements

#### 3.1 User Interface Requirements

The users can install Docker on Linux, Windows or MacOS and the main user interface will be the command line interface (CLI) of their operating system. There is no graphical user interface.

#### 3.2 Hardware Interfaces

To use a CLI, a monitor and a keyboard is required. Also, 2.5GBs of memory and an internet connection is required to download and run our container.

#### 3.3 Software Interfaces

Docker Community Edition has to be installed in order to download and use our container.

### 4. System Features

The lab will consist of two sub networks that are connected to each other through only one machine in the lab. In order to do that, the user will have to pivot through that machine to access the other sub net. This can be done using IPtables that basically allows you to set network rules for any machine in the network [TBD: 2]. 

#### 4.1 Configuration of vulnerabilities and exploit path of Computer 1
##### 4.1.1 Brief Description

Admin must configure a web site to be hosted on this computer with a SQLi vulnerability and create a buffer overflow vulnerable code. User must find and exploit this vulnerability to gain access to host of this website and then find the buffer overflow vulnerability and exploit it to access root privilege shell. After user has root privileges then he can find necessary information related to the storyline and gather IP number of the next computer in the network.

##### 4.1.2 Vulnerability and Configuration

1. To host the website, mysql, php and apache2 services must be downloaded and installed to the hosted Linux (Ubuntu) container.
2. Linux Apache MySql PHP (LAMP) must be configured to run integrated with each other.
3. Hosted website moved to web-root directory (for apache2 the path is: /var/www/html).
4. Intentionally, user inputs coming from the query done in Login.php will not be sanitized and used directly in the query that is used in back-end to enable SQLi login bypass vulnerability.
5. A new rule added to IP tables to serve SSHDaemon on IPv6.
6. A buffer-overflow vulnerable C code shall be written and compiled. After compilation created executable file, suid and x bits are set to this file. The file then is placed between suid binaries in the system. Last, C source code of that executable is deleted.

##### 4.1.3 Exploitation Path

1. User enumerates the machine to find running services.
2. As a result of enumeration user finds hosted website.
3. User enumerates website and reaches to login page of the website.
4. User injects SQL queries with username and password strings to check if there is any SQLi vulnerability.
5. Then user gains unauthorized access by SQLi login bypass.
6. User finds SSH private key in the website.
7. User finds that SSH daemon is hosted on IPv6 and connects to SSH port on IPv6 with found key.
8. After user gains initial shell, s/he does port enumeration process and finds the buffer overflow vulnerable root privileged executable binary file.
9. User does reverse engineering on suid binary to exploit the buffer overflow vulnerability and gains access to root privileged shell.
	After gaining this shell then user can find necessary information in that computer to connect to next computer.

#### 4.2 Configuration of vulnerabilities and exploit path of Computer 2

##### 4.2.1 Brief Description

User need to anonymously connect to FTP server and exploit a buffer overflow vulnerability hosted on the remote service and exploits a cronjob to gain root access. After gaining root access user gets a hint about port knocking for connecting to 3rd computer.

##### 4.2.2 Vulnerability and Configuration

1. Buffer-overflow vulnerable C code is written and hosted as a remote service on the server.
2. FTP server is set-up. FTP configuration file must be edited to allow anonymous login access and saved.
3. A cronjob is set to run a bash script in a specific directory for once in a minute.

##### 4.2.3 Exploitation Path

1. User enumerates the server to find running services.
2. User finds out that FTP port is open.
3. User connects to FTP port and tries to login anonymously.
4. After User logins succesfuly, downloads suspicious C source code and bash script from the server.
5. User finds out that source code to be serving remotely on the server.
6. User connects to necessary service remotely and checks the functionality.
7. User finds buffer-overflow vulnerability in that source code.
8. User exploits that vulnerability and gains initial shell.
9. With post-enumeration result user finds a cronjob which executes every minute.
10. User finds that cronjob executes a bash script under a specific directory.
11. User modifies that file and next execution of that cronjob will spawn a new shell for the user.
12.  To spawn that new shell, user must set up a listener on the server and necessary cronjob should be moved in. Then user catches the reverse shell that spawned with root privileges and gains root access.
13. User finds a note including a hint for 3rd computer.

#### 4.3 Configuration of vulnerabilities and exploit path of Computer 3
##### 4.3.1 Brief Description

Admin configures port knocking service and downloads and installs a text editor with a version which is vulnerable to shell escape attack. User must gain access to server with port knocking and after gaining an initial shell he must use shell escape method to spawn a shell and gain root access.

##### 4.3.2 Vulnerability and Configuration

1. Admin downloads and configures port knocking service.
2. Admin configures the LAMP server must to run integrated with each other.
3. Files that are going to be hosted on the website are moved into web-root directory.
4. For allowing remote code execution, input sanitization will not be done on websites functionality back-end.
5. A shell escape attack vulnerable version of text editor must be installed by admin.

##### 4.3.3 Exploitation Path

1. User enumerates the computer and finds the services running services on it.
2. User need to use the hint given on previous machine to implement port knocking.
3. After necessary port knocking process is done, user enumerates server again and finds a hosted website on the server.
4. User enumerates the site and finds a functionality is vulnerable to remote command execution
5. User exploits this vulnerability to gain reverse shell from the website.
6. User does post enumeration after gaining initial shell.
7. With post enumeration results user finds out that s/he can run some high privilege commands without sudo password.
8. The command user can run provides editing a specific file with a text editor.
9. After running that command and opening the text editor, user tries to spawn a shell with shell escape method.
10. User gains root access after these processes.

#### 4.4 Configuration of vulnerabilities and exploit path of Computer 4
##### 4.4.1 Brief Description

Admin intentionally misconfigures the NFS Share and user uses this misconfiguration to access to server. Then user finds a bash script with root privilege and gains root access with it. 

##### 4.4.2 Vulnerability and Configuration

1. Admin setups SSH Service.
2. Admin installs and configures RPC-Bind Port Mapper service.
3. Admin prepares NFS Shares and does necessary configurations on them.
4. Admin creates a simple bash script.
 

##### 4.4.3 Exploitation Path

1. User enumerates the computer and finds running services.
2. After enumeration user finds out that a RPC-Bind (Port Mapper) service is being served.
3. User enumerates the service and observes publicly available NFS-Shares.
4. User downloads these Shares and enumerates in his/her own computer.
5. In order the user to enumerate these files, the permissions must be same with the owner of the Share. 
6. After user done necessary settings, NFS-Share can be examined in user’s computer.
7. User places his/her created SSH key with required arrangements and connects to server with SSH.
8. User does post enumeration after gaining initial shell and explores a bash script with root permissions.
9. After user observes that script, s/he examines that it is a single line simple bash command.
10. User creates a file with exact same name of that used bash command and writes shell spawning bash command to that file and saves.
11. User makes that file executable and directory of that file is added to PATH variable. In this way, when this root owned script executed, instead of that bash command user created executable file will run with root permissions and user will gain a shell with root permissions.

### 5. Other Nonfunctional Requirements

#### 5.1 Performance Requirements

Since running Docker container use the resources of a PC like a virtual machine, before converting the configured machines into containers, lightweight operating systems and applications must be used.
 
### Appendix A: Glossary

**Admin:** A person responsible for running technically advanced information systems. Short for
Administrator.  
**Bash:** Bash is a Unix Shell and command language written by Brian Fox for the GNU Project as
a free software replacement for the Bourne shell.  
**Buffer-overflow:** Buffer-overflow is an anomaly where a program, while writing data to a buffer,
overruns the buffer’s boundary and overwrites adjacent memory locations.  
**Capture The Flag:** Is a special kind of information security competitions. There are three common
types of CTFs: Jeopardy, Attack-Defence and mixed.  
**Cron-job:** The software utility cron is a time-based job scheduler in Unix-like computer operating
systems.  
**Cross-Platform:** Able to be used on different types of computers or with different software
packages.  
**Cryptograpgy:** The study of codes, or the art of writing and solving them.  
**Cyber Security:** Cybersecurity is the body of technologies, processes and practices designed to
protect networks, computers, programs and data from attack, damage or unauthorized access. In a
computing context, security includes both cyber security and physical security.  
**Daemon:** In multitasking computer operating systems, a daemon is a computer program that runs
as a background process, rather than being under the direct control of an interactive user.  
**Docker Container:** A standardized unit of software. Package software into standardized units for
development, shipment and deployment.  
**Docker Hub:** Docker Hub is a cloud-based registry service which allows you to link to code
repositories, build your images and test them, stores manually pushed images, and links to Docker
Cloud so you can deploy images to your hosts.  
**Docker:** Docker is the company driving the container movement and the only container platform
provider to address every application across the hybrid cloud.  
**Enumeration:** Is a complete, ordered listing of all the items in a collection.  
**Exploit:** A software tool designed to take advantage of a flaw in a computer system, typically for
malicious purposes such as installing malware.  
**Forensic:** Scientific tests or techniques used in connection with the detection of crime.  
**File Transfer Protocol (FTP) :** The File Transfer Protocol (FTP) is the standard network protocol
used for the transfer of computer files between a client and server on a computer network.  
Hackathon: An event, typically lasting several days, in which a large number of people meet to
engage in collaborative computer programming.  
**Hardware:** Computer hardware is the physical parts or components of a computer, such as the
monitor, keyboard, computer data storage, graphic card, sound card and motherboard.  
**Initial Shell:** First shell user gets to execute arbitrary commands on the system.  
**Lightweight System:** The term lightweight is sometimes applied to a program, protocol, device,
or anything that is relatively simpler or faster or that has fewer parts than something else.  
**Network:** A group or system of interconnected computers.  
**Network File System (NFS):** The Network File System (NFS) is a client/server application that
lets a computer user view and optionally store and update files on a remote computer as though
they were on the user's own computer.  
Operating System: The low-level software that supports a computer's basic functions, such as
scheduling tasks and controlling peripherals.  
**Penetration Testing:** A penetration test, colloquially known as a pen test, is an authorized
simulated attack on a computer system, performed to evaluate the security of the system.  
**Port:** A port is an endpoint of communication in an operating system.  
**Port Knocking:** Port knocking is a method of externally opening ports on a firewall by generating
a connection attempt on a set of prespecified closed ports.  
**Privilege:** A special right, advantage, or immunity granted or available only to a particular person
or group.  
**Remote Code Execution:** Remote code execution is the ability an attacker has to access someone
else's computing device and make changes, no matter where the device is geographically located.  
**Reverse Engineering:** The reproduction of another manufacturer's product following detailed
examination of its construction or composition.  
**Root Privilege (Root Permission):** A permission level that grants access to every possible
authorization on computer.  
**RPC-Bind:** A close analog of BIND service.  
**Sanitization:** Process made to prevent code injection problems.  
**Server:** A server is a computer program that provides services to other computer programs (and
their users) in the same or other computers.  
**Shell:** A Unix shell is a command-line interpreter or shell that provides a traditional Unix-like
command line user interface.  
**Shell Escape Attack:** Escape and stringify an array of arguments to be executed on the shell.  
**Shell Script:** A shell script is a computer program designed to be run by the Unix shell, a
command-line interpreter.  
**Shell Spawn:** Calling a shell to communicate with kernel directly.  
**SQL Injection Attack (SQLi):** SQL Injection (SQLi) refers to an injection attack wherein an
attacker can execute malicious SQL statements (also commonly referred to as a malicious payload)
that control a web application’s database server (also commonly referred to as a Relational
Database Management System – RDBMS).  
**SQL Query:** A query is an inquiry into the database using the SELECT statement.  
**SSH Key:** SSH keys serve as a means of identifying yourself to an SSH server using public-key
cryptography and challenge-response authentication.  
**Secure Shell (SSH):** SSH, also known as Secure Socket Shell, is a network protocol that provides
administrators with a secure way to access a remote computer.  
Standard User: User with restricted permissions.  
**Sub Network:** A part of a larger network such as the Internet.  
**Suid Bit**: SUID (Set owner User ID up on execution) is a special type of file permissions given to
a file.  
**Virtual Machine:** A virtual machine (VM) is an operating system (OS) or application
environment that is installed on software, which imitates dedicated hardware.  
**Vulnerability:** A vulnerability is a weakness which allows an attacker to reduce a system's
information assurance.  

### Appendix B: To Be Determined List

[TBD:1] Computer number in network will be increased, how much different computers are going to be added and all of their vulnerabilities and how are they going to be configured will be determined later.  
[TBD:2] We have yet to decide which of the 2 computers from the sub nets will be used for that purpose.

