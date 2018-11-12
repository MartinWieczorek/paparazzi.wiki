To create a virtual magnetometer there are 2 task to solve:
  1. Create a paparazzi module 
  2. Disable the real magnetometer

### 1. Create a new module:  

How to make a new module is described in another page: [[Making a Module|Making a Module]]  
Beside creating a new module you have to register your module for data from the datalink since the virtual data is sent via IVY. This will happen in the .xml file of your module.

  `<datalink message="CAMERA_THETA" fun="getTheta()"/>`

In `message` you can say for what message type you want to register and in `fun` you specify a callback function that will be called when new data arrives. Of course the message CAMERA_THETA needs to be defined in the messages xml. In paparazzi 5.12 you can find this file in `sw/ext/pprzlink/message_definition/v1.0/messages.xml`. Be careful to put messages for data that you want to send to the copter in the `<msg_class name="datalink">`. Also choose an id that is not used and use `link="forwarded"` in your message definition.

Ok, back to our module. Now that we specified a callback function in the module xml, we have to create it and make it read new data. Therefor create the function in your .h and .c file. To read new data you can use a makro that will be created for all datalink messages. `DL_MESSAGE_NAME_paramter(dl_buffer)`  

In our case this will look like `cameraHeading = DL_CAMERA_THETA_theta(dl_buffer);`. With cameraHeading being a global variable this enables all other functions to get access to the sent data.

Beside some processing functions there is another important step you need to consider. You have to publish the processed data to the copter itself. To do this we used the copters messaging system like it was done in the real magnetometer module. To send data to the copter you can use the ABI-messaging system of the copter. The advantage of this is that it will automatically tell all other modules that are interested in magnetometer data that new data was processed. The function call looks like this:  

    VECT3_COPY(imu.mag, mag);  
    AbiSendMsgIMU_MAG_INT32(IMU_ASPIRIN2_ID, now_ts, &imu.mag);   

In the first step we copy our processed mag data into the global imu struct and after that we publish this data using the ABI-system with the appropriate call for imu-magnetometer data.

Now should our module be able to handle the external magnetometer data



### 2. Disable the real magnetometer:  

To only use the data from the virtual magnetometer we need to disable the real one. Otherwise the data of both would be mixed. But luckily this is pretty easy. The only thing you have to do is to add a line in the airframe.

    <target name="ap" board="lisa_mx_2.1">
       <!-- MPU6000 is configured to output data at 2kHz, but polled at 512Hz PERIODIC_FREQUENCY -->
       <define name="ASPIRIN_2_DISABLE_MAG" value="1" />
    </target>

In the airframe where you define your target and the board you use, you need to add `<define name="ASPIRIN_2_DISABLE_MAG" value="1" />`. This will disable the real magnetometer of the copter which is directly on the board.

To make use of your virtual magnetometer data you need to tell paparazzi that you want to use magnetometer and maybe also that you don´t want to rely on the heading of the GPS data.

    <module name="ahrs"          type="float_cmpl_quat">
        <configure name="USE_MAGNETOMETER" value="TRUE"/>
        <configure name="AHRS_USE_GPS_HEADING" value="FALSE"/>
        <define name="AHRS_GRAVITY_HEURISTIC_FACTOR" value="0"/>
    </module>


