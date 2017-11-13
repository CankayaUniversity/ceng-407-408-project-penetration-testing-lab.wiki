# 1. Penetration Testing

A penetration test is an authorized controlled attack on a computer system that aims to find security weaknesses, and ways to access data. 
An effective penetration test almost always involves one or more skilled hackers, who will attempt to gain access to your systems starting only with what a regular, unauthorized attacker might have. The level of starting access given to the testers and the scope of the test may vary from simply attacking a web application, to getting access to the office building by disguising yourself as maintenance workers, to breaking in during the night.
In many parts of the world, transactions of governments and banks are being done via internet and all the data is transferred to online servers. In this situation, providing security personnel with real experience in dealing with intruders, uncovering aspects of security policy that are lacking, providing feedback on the most at risk routes into your system, training developers to make fewer mistakes are crucial and highlights the significance of cyber security [1].

## 1.1 Penetration Testing Laboratories

We have decided to create a platform where aspiring testers can practice their penetration testing skills. Some tools that provide similar online services already exist, such as vulnhub, pentestit, hackthebox and over the wire [2].
In vulnhub, you can download images of virtual machines that are meant to be vulnerable and then try to get into the machine and elevate your privilege escalation to highest possible. Remaining two hosts a virtual private network that have various machines in it with different level of difficulties and the purpose here is the same as others, try to breach the network and break into machines. Beside, hackthebox and overthewire has specifically configured virtual machines that can be accessible via SSH connection. What we are going to do that is different from those examples mentioned above is that our platform is community driven, utilizing story lines to make it more fun and interesting, and is going to be developed using Docker containers which is a hardware independent platform with plenty of built-in features that enables easy control among the devices.
1.2 Known and Commonly Used Attacks
Our lab will consist of 6 machines will be divided into two sub networks, each machine will require different set of skills along with different level of difficulties. Some of the exploits that we are going to put on machines can be broken into 3 main category; web-based exploits, daemon misconfigurations and privilege escalation attacks. Some of the popular web-based attacks are SQL injection[3][4][5], Cross-Site Scripting (XSS)[6][7], Local File Inclusion (LFI) and Remote File Inclusion (RFI)[8]. The main reason why most of these attacks exists in the wild is the lack of proper sanitization.
Developer assumes that user input would most likely be as intended and thus they don’t handle the user input properly and take it for granted. When user input has unintended strings, the application generally crashes if it was unintentional. But that string when properly crafted could lead to a compromise of the webserver. SQL injections are the type of attacks where user can issue SQL queries and leak sensitive data from the database. XSS is another attack vector that only affects the end user. This attack allows the attacker to inject its own JavaScript code into a vulnerable page which then can be used for phishing attacks. These are the most common attacks we can observe in wild. The second type of attacks are dependent on the daemons/services running on the server. There are many services running on servers for many different purposes. Some enables you to interact with the server remotely, some for file transfer and some for network management in an enterprise. Let’s consider DNS protocol, which is a very simple and crucial protocol for translating domain names into IP addresses. There are name servers all around the world that keep tracks of these records. There are many different record types for different purposes, for example, DNS keeps mail servers as "MX" records while "A" record simply specifies an IP address for a normal host. DNS is a hierarchical system, each level in hierarchy can be provided with another server with different ownership. There are masters and slaves in this system. Slaves asks the master for a copy of records for a particular part which is called zone and the whole process is called zone transfer [9]. It is the mechanism masters use to update its DNS data. If it’s not properly configured, an attacker can pretend to be a slave and asks for this information. This is actually a huge security hole since DNS data the attacker receives can be used to decipher the topology of a company' network. This is just one of the examples for daemon misconfigurations and what it could lead to. Lastly, privilege escalation attacks usually comes into play after the server is compromised and unauthorized remote access is gained. When you get the initial shell, it is most likely that it is going to be a limited shell since the external service you have compromised is configured to have not much privilege on the system, in general. Thus you will have to escalate your privileges to gain full control over the machine. For this, you need to enumerate the system and identify the possible attack surfaces for that purpose. For example, you might encounter an executable running with higher privileges and has SUID bit set. SUID bits enables lower privilege users to execute files without having to be the owner of the file. This file might be vulnerable to buffer overflow which upon exploitation gives you the ability to execute commands with higher privileges. There are many other types of attacks with different attacks surfaces but there are also many hardening methods.

# 2. Docker Platform

The significance of Docker here is its power of enabling independence between applications and infrastructure. Furthermore, it has thirteen times faster deployment time, very high portability which enables your app to run on any machine which has Docker and it has built in security capabilities [10]. This part also creates the difference of our project between other existing penetration testing labs and virtual machines, thanks to Docker our pen-test environment and virtual machines on that cloud will have a higher respond rate, they will be easier to configure and it will be easier for people to access and use.

# References

[1] E. Byres, J.Low, “Page The Myths and Facts behind Cyber Security Risks for Industrial Control Systems” , p. 1-3

[2] https://www.hackthebox.eu/ , https://www.vulnhub.com/ , http://overthewire.org/wargames/ Available: 13.11.2017

[3] https://www.owasp.org/index.php/SQL_Injection Available: 13.11.2017

[4] C. Sharma, Dr.S.C. Jain, “SQL Injection Attacks on Web Applications” Page 12-68, Volume:4, Issue 3,March 2014

[5] K. Natarajan, S. Subramani, “Generation of SQL-injection free secure algorithm to detect 
and prevent SQL-injection attacks ”, Procedia Technology 4 ( 2012 ) 790 – 796 

[6] S. Gupta, B.B.Gupta, “Smart XSS Attack Surveillance System for OSN in Virtualized Intelligence Network of Nodes of Fog Computing”, International Journal of Web Services Research, 2017, p.1-3

[7] “Protecting Web Applications from Cross-Site Scripting Attacks”

[8] Method and system for detection of remote file inclusion vulnerabilities

[9] https://www.sans.org/reading-room/whitepapers/dns/securing-dns-zone-transfer-868

[10] https://www.docker.com/what-docker
