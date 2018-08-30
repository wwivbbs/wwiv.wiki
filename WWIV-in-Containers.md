
To run WWIV in containers, we'll want to sort out a few things. 

## What do we have today?

1. What's persistent data.  This is usually the following:
   1. data/
   1. dloads/
   1. gfiles/
   1. msgs/
   1. scripts/
   1. *.log files in the root.
   1. config.dat/config.ovr in the root.
   1. config.ovr in the root
   1. INI files
1. What is ephemeral
   1. The binaries
   1. readfile files, documentation
   1. attach/ 
   1. batch/%n 
   1. temp/%n
   1. upgrade.{bat,ps1,sh}

## What's the goal

Goal: To make it easy to run wwiv natively in a container.  To do so we need to clearly separate persistent from ephemeral and decide what will go in to the ephemeral container and what will go into the data volume and allow that to work seamlessly with upgrade and rollbacks.
 
