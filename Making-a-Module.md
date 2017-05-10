1. check if code already compiles, so only you new module could make errors
2. integrate your new module into the airframe
  - e.g. in /conf/airframes/ovgu/fink3_max.xml
    - in `<modules>` load your new module: `<load name="newModuleName.xml"/>`
3. to load this module the xml-File has to exist in /conf/modules/
  - so create there a new file: newModuleName.xml
     - tip: use another xml-file as template
     - change the name to your new module
     - create a description
     - `<header>` tells paparazzi what headers you need
     - `<init fun="functionName()"/>` calls a function once at start
     - `<periodic fun="functionName()" freq="number of Hz"/>` defines the periodic function and its call-rate
     - `<makefile>` is used to tell what source-files to use
4. now paparazzi knows what files and functions to use, so lets create them
  - create a folder for your module in: /sw/airborne/modules/
     - the foldername has to be the same like the name of the module in the xml-file
  - inside the folder create and fill the c- and h-files you declared in the xml-flie and everything else you need