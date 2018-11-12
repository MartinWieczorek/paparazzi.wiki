To create a virtual magnetometer there are 2 task to solve:
  1. Create a paparazzi module 
  2. Disable the real magnetometer

Create a new module:  

How to make a new module is described in another page:  
Beside creating a new module you have to register your module for data from the datalink since the virtual data is sent via IVY. This will happen in the .xml file of your module.
  <datalink message="CAMERA_THETA" fun="getTheta()"/>

In "message" you can say for what message type you want to register and in "fun" you specify a callback function that will be called when new data arrives. Of course the message CAMERA_THETA needs to be defined.

