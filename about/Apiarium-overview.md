[**Home**](Home) > **Apiarium Overview**

#So you're a hacker.
-read _security professional_-

Maybe you could get better.

Don't be offended, we just feel that everyone needs to go to the range every day.
The only thing with practice ranges is that they take a lot of work.

Currently, There are 5 modules building out Apiarium: Queen, Worker, Drone, Comb, and Outyard.
> ### Queen
provides both html and command line interfaces to control the actions for all modules. From the command line, **Queen** is meant to look and feel very similar to metasploit. From the web, the focus is to create a clean working pane from which an admin can do all of things they would do from the command line. 

> ### Worker 
plugs into your range and acts as an inject platform. With it you can inject social engineering and executable exploits over a network. **Worker** is a client that installs on either a node in your infrastructure or a **Comb**, making it a versatile tool when using **Apiarium** in an existing range.

> ### Drone
 is a full-featured traffic generator that looks real and builds on the inject platform provided by **Worker**. Like **Worker**, **Drone** is a client that installs on either a node in your existing range or a **Comb**
 Eventually, this should be a fully configurable and scalable, capable of simulating any sort of realistic looking traffic load on a network. This is not a load tester, but a tool for validating snort rules and such.

> ### Comb
 is a [docker instance](https://www.docker.com/what-docker). Plain and simple. We just have it cued up to host either **Worker**, **Drone** or both. Comb works great for creating more endpoints on your range without eating lots of resources.

> ### Outyard 
gives you the ability to simulate a slice of the internet, complete with working DNS names and root hints. We already have a sampling, but if you have specific sites you want to emulate, loading them is quite easy.

### More information

This wiki is the main source of documentation for **developers** working with (or contributing to) the Apiarium project. Sections include:
* [[About Worker|Apiarium-overview]] (this section) - introducing Apiarium, why we built it and what it does
* [[Project and Community|Apiarium-project-and-community]] - the open-source project, our community and how to contribute
* [[Setup Guide|Setting-up-Apiarium]] - a step-by-step guide to setting up and running Apiarium
* [[Technical Documentation|Apiarium-technical-documentation]] - technical documentation on Apiarium and its sub-systems

### Additional support / resources

* [[Talk to us]] (and other community members) through various channels 


[contact]: mailto: