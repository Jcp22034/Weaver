# !THIS TOOL IS NOT UNDER ACTIVE DEVELOPMENT!
This tool is not maintained and may not work on the most recent versions of greyhack.

# A re-write is in progress to use the [GreyTILBE library](https://github.com/Jcp22034/GreyTILBE) (as I intended when I wrote the library)

# Last tested on game version
0.8.5108a - Released 03/03/2024 [Patch notes](https://steamdb.info/patchnotes/13625029/)


# Weaver: a Tool for Turning Exploits into Stories - Big thanks to Nil for writing this sales pitch

Weaver is an opensource tool made for the hacking-sim mmo Grey Hack. Users should not attempt to use Weaver
to circumvent real world network security systems. 

As the simulated web of Grey Hack takes on new users and the world grows in social complexity, Ellipse OS
can be leveraged through Grey Script to provide a streamlined social engineering experience. Weaver aims to
help users create fantastic schemes to reach their target-- whatever the job.

Through its bespoke suite of functions, Weaver will enable methods of attack (and stealth) which have only
been previously available to seasoned coders and rshell experts. 

Generate RAT exploits with preloaded templates.
Control the name of rshell processes on targeted systems.
Elevate your connection to targets through the rshell persistence mechanism.
Snatch accounts, credentials, and data on your target's network movements with ease.

These features are only the beginning; whether you clear the logs or brick the system when you're done,
Weaver is the perfect tool to write your next chapter in social engineering.

# Current Version - 1.4.1 (Woo, subversions)


# Changes since last version
 - Session selection ID validation checks for index instead of length
 - Fixed typos
 - Download command now checks for READ permissions on target file instead of WRITE
 - If the process requested to kill is the first in the list, it will now be properly detected
 - Fixed a crash that would occur when using the download command


# Notes
 - Brick command cannot be run more than once on a session

# TODO
 - Re-write to use GreyTilbe
 - User suggestions!


# Requirements
 - metaxploit.so library in /lib folder

 - crypto.so library in /lib folder

 - librshell.so library in /lib folder

 - Control over local router port-forwarding rules


# Installation
Compile the Weaver.src script, it will do anything it can automatically

Before first startup, you *will* need to add a port forwarding rule onto your local router

Note - The default port 1222 for rshell services, but you can use another if that one is being used

# Template Usage
**Rules for template usage:**

Note -  ***$** is used as the **metaxploit library object** in this example*

To run rshells, you *must* call **$.rshell_client("\*IP\*",\*P\*,"\*PN\*")** - \*IP\* \*P\* and \*PN\* are replaced when using the generate command with the IP, port and process name respectively.

To declare a file as a template, you *must* set the extension to '.wt' and place it inside of your Weaver/Templates folder!

## Credits

+ Jcp22034 - Development & Documentation

+ Nil - QA & Documentation

+ Cotillion11 - QA
