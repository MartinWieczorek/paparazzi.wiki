To create a virtual magnetometer there are 2 task to solve:
  1. Create a paparazzi module 
  2. Disable the real magnetometer

Create a new module:  

How to make a new module is described in another page: (TODO link to page)
Beside creating a new module you have to register your module for data from the datalink since the virtual data is sent via IVY. This will happen in the .xml file of your module.

  ´<datalink message="CAMERA_THETA" fun="getTheta()"/>´

In ´message´ you can say for what message type you want to register and in ´fun´ you specify a callback function that will be called when new data arrives. Of course the message CAMERA_THETA needs to be defined in the messages xml. In paparazzi 5.12 you can find this file in `sw/ext/pprzlink/message_definition/v1.0/messages.xml`. Be careful to put messages for data that you want to send to the copter in the `<msg_class name="datalink">`. Also choose an id that is not used and use `link="forwarded"` in your message definition.

