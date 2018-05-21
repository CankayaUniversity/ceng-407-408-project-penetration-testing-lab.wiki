# Installation Guide

This training environment runs on an Ubuntu Server which is open for VPN connection.

1. First, user needs to have a VPN client to establish a connection.
2. We prefer OpenVPN which is a free software and available for multiple platforms (https://openvpn.net/).
3. After installing OpenVPN, user must get the file named "connection.config" from our website. [(link to config file)](https://pentestingcontainer.wordpress.com/)
4. Next, user must enter and run these code lines below into terminal in order: (Windows users can run same command on PowerShell)
5. `sudo openvpn connection.config`
6. `sudo dhclient tap0`

Now user should be connected to the first container of the training environment and be able to use the training environment without a problem.

# User Manual

**Important Note:** This training environment is not for begginers. In order to advance you need to have a basic knowledge of attacks and exploits. You can improve your skills from other environments like [OverTheWire War Games](http://overthewire.org/wargames/bandit/)

Since this environment runs on an Ubuntu server without a Graphical User Interface there is only Command Line Interface to navigate so knowing basic Linux commands is crucial. You need to find the hidden file to finish this training. You will find hints as you proceed.