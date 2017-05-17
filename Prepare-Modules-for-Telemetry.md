- at first you have to define how your message looks like, therefor create a new message-entry in /conf/messages.xml
     - ! it must have a unique id (and name should also be unique)
     - the `<field>`-entry defines the variables the message contains
- after defining the message build paparazzi again to take over the changes

- now that paparazzi know how the message looks like you can adjust you module to send these data
     - in your h-file `#include "subsystems/datalink/telemetry.h"`
     - in your initFunction() call `register_periodic_telemetry( DefaultPeriodic, PPRZ_MSG_ID_<MESSAGE_NAME>, send_dataName_telemetry)`
     - send_dataName_telemetry(struct transport_tx *trans, struct link_device* link) is a function that has to be created
     - inside this function use the macro: `DOWNLINK_SEND_<MESSAGE_NAME>(DefaultChannel,
    DefaultDevice, "Pointers to the data to transmit")`
     - the pointer must correspond to the structure of the message

- at last you have to add your message into the telemetry.xml
     - e.g. in /conf/telemetry/ovgu/free_flight.xml 
     - in `<process name="Main">` and `<mode name="default" key_press="d">`
     - insert `<message name="<MESSAGE_NAME>" period="in seconds">`

