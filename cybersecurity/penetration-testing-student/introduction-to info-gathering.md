# Introduction to Information Gatherings

## What is Info Gathering

* first phase of any penetration test
    + involves gathering or collecting information about an individual, company, website, or system that you're targeting
* the more information you have on your target, the more successful you will be during the latter stages of a penetration test
* information gathering is typically broken down into two types:
    + passive info gathering
    + active info gathering
* the more known about your target, the more successful it will be in later stages

## Target Scoping

* what you're supposed to test, and what you're not supposed to test

## passive v. active reconnaissance

Passive and active reconnaissance in a bit more details, by the end of the lesson you will understand:

* the difference
* a simple, repeatable recon strategy to follow before using tools

### examples of passive reconnaissance characteristics and data

characteristics:

* no direct connection to target servers
* low risk of detection
* usually performed first

examples of passive recon data:

* domain registration information
* DNS records
* public website content
* search engine results
* publicaly available e-mail addresses

### examples of active reconnaissance characteristics and data

characteristics:

* sends traffic to target
* increased visibility
* typically performed after passive recon

examples:

* live hosts
* open ports
* running services
* network responses

## Website Recon & Footprint

Plugin Recommendations:

* **BuiltWith** 
* **WebHTTRack**

## WhosIs Enumeration

*ZoneTransfer.me*

*DNS Dumpster*

## WAF with wafw00f

wafw00f [WEBSITE]

## sublist3r

Subdomain Enumberation with Sublist3r

## Google Dorks

Examples:
 
site:*.ine.com

intitle: index of

waybackmachine

Google Hacking Database

## Email Harveasting w/ the Harvester

TheHarvester
URLScan

## DNS Zone Transfers

ZoneTransfer.me

Passively, a DNS lookup or *DNSRecon* doesn't really provide much information. DNS Enumeration could parse through public records that are available, or perform a DNS Zone Transfer automatically. Or a DNS bruteforce - trying to identify records via subdomains.b 
                                                        DNSZoneTransfer functionality **must** be enabled.
                                                        *A Record* points to the IP address of the server.

### Fierce

>

## Host Scanning

The best for analshizing being . How can we find all of the devices or host on a network? Two of the most common and best ways is a pingsweep or nmap scan

*NetDiscover* works by sending ARPrequest.

## Port Scanning with nmap

Focused on port scanning with TCP/UDP.

Default nmap scan:

Entire range of ports (65535)

> nmap -Pn -p x.x.x.x

Remember this scan would take a few minutes considering we're scanning the entire range of ports.

> nmap -Pn -p 80 x.x.x.x

Scanning just port 80

> nmap -Pn -p 80,445,3389 x.x.x.x

Scanning port 80, 445, 3389 (web, SMB, RDP)

> nmap -Pn -F x.x.x.x

Fast scan

> nmap -Pn -sU x.x.x.x

nmap does TCP port scans by default, this command specifies UDP.

You may want to speed up or slow down scans, in order to be quicker or more stealthy which is required in many scenarios. You can also do a more verbose scan which is detailed below.

> nmap -Pn -F -sV x.x.x.x

when performing service and service version detection scans, it will take comparatively much longer than a standard scan.

Operating system detection scan, which is not always accurate or conclusive (will take additional time as it gathers and provides much more detail):

> nmap -Pn -F -sV -O x.x.x.x

Default nmap script scan:

> nmap -Pn -F -sV -O -sC x.x.x.x -v 

This will run a list of nmap scans on ports that are currently open. In order to identify or enumerate more information from the open ports. Also, understanding OS or service processes will allow you to recognize a version and potentially find an exploit that affects it in particular.

Aggressive scan combine service version detection, OS detection, and default nmap script scan into one. Denoted by *-A*

You can speed up a scan by using nmap timing templates. In the options summary in the nmap man pages, the timing options are described and can convey each speed:

Use *-T* to adjust timer

There may be an IPS or IDS on the network which leads you to slow the scan down.

> nmap -Pn -F -T5 -sV - O -sC 10.4.19.218 -v 

This will ultimately create a lot of packets and traffic which can subsequently create a Denial-of-Service;. So ensure that you proceed with caution.

You can also output the port scan into a file. Which can come in three formats:

* normal - same way they appear in the terminal
    + nmap -Pn -F x.x.x.x -oN test.txt
* xml format - output can be imported into a framework like metasploit
    + nmap -Pn -F x.x.x.x -oN test.xml

 ---
