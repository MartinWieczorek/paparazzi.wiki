This page will describe how we used the flightplan for our project. For a full documentation please look at [[paparazzi's wiki| https://wiki.paparazziuav.org/wiki/Flight_Plans]]

The goal was to enable the copter to fly autonomously in the arena. Therefore we searched for a way to fly the copter without remote control. The easiest way was to use a list of waypoints and the copter flies to one after the other. But that would not enable us to create a swarm-like behaviour if only fixed positions are allowed.  
Some in-code solution has to be found to make it more flexible. Just creating a waypoint and giving it to the copter didn't work for us. Thus we search further in paparazzi's documentation for a solution. And the we discoverd that it is possible to directly set the coordinates of the waypoints that are already created by the flightplan.

So let's go through the blocks of [[this flightplan| https://github.com/MartinWieczorek/paparazzi/blob/VirtGPS/conf/flight_plans/ovgu_VirtGPS.xml]] to understand what the copter will do:

  - Block "Wait GPS" :
    - The first block in the flightplan is also where the program starts
    - At first we disable throttle and wait for a valid GPS signal since we need it for navigation
    - If this condition is fulfilled we jump to the next block 
  - Block "Geo init" : 
    - In this block we wait for 10 seconds
    - While we wait for this block to end we also set ground and altitude reference to the current copter Position. What this does is to set the origin of the copter's coordinate system to its current position. If we won't do this the copter would have huge offsets in its position and height and position measurements would give wrong values.
  - Block "Holding Point" : 
    - This block again tells the copter to keep calm and do nothing
    - Since this block has no condition inside it it won't change this state itself. So this is the point where we need user input to proceed. That means that the user needs to double click the next state that shall be active. The user input happens in the GCS window of paparazzi and the next state we want to enter is "Start Engine".
  - Block "Start Engine" : 
    - Here we start engines, so the motors will start turning.
    - Again we need user input to proceed with "Takeoff".
  - Block "Takeoff" : 
    - Here the copter will start ascending. Since we set the waypoint "HOME" to the current position and and specify "HOME" as waypoint in the stay command, the copter should move only upwards and not to the sides.
    - Another new line of code is the except command. Here we tell the copter that it shall leave this block if a height above 0.5m is measured. If that happens it will change to the "Standby" block.
  - Block "Standby" : 
    - This is the core block for our project. Here we start our module with the "enableCopterSwarm()" function. And we set the waypoint "SWARM" as the active one. Since this waypoint is always updated in our module so that the copter will move on its own.
    - We leave this state if a height lower than 0.1m is measure, because it is highly likely that the battery will be empty when that happens or some other unexpected event made the copter dropping in height. In either case the copter should land itself. 
