how to make the copter move:
 - look into flightplan /conf/flightplans/ovgu/ (e.g. free_flight.xml)
 - there are several blocks that define stages the copter can be in
 - here you can access and set values, call functions and tell the copter how to adjust pitch, roll and yaw for flight
 - e.g. in the start-block you see:
    - `<attitude pitch="finken_actuators_model.pitch" roll="finken_actuators_model.roll" yaw="finken_actuators_model.yaw" throttle="finken_actuators_model.start" until="pos_z > 0.5" vmode="throttle"/>`

 - pitch, roll and yaw are affected by finken_actuators_model, so you have to adjust these values in your code