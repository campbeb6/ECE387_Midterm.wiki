#Arduino Breakdown
##   I/O
        *The arduino mega has a single input, the serial in from the bluetooth module.
         The tx pin on the bluetooth module is connected to the rx0 pin on the arduin0.
        *The arduino has 7 outputs. 
           1. the serial out to the bluetooth module (tx0 arduino to rx bluetooth)
           2. 2 speed pins for the motor driver (pins 2 and 7 arduino, enableA and 
              enableB on motor driver)
           3. 4 directional control pins for the motor driver(pin3-6 arduino, IN1-IN4 
              motor driver)

        *The arduino recieves the serial data from the processing sketch via the H6-06 
         bluetooth module
        *3 bytes of data are sent to the arduino corresponding to these values: drive 
         mode, right motor speed, and left motor speed.
        *The arduino sets the directional control pins high or low based on what drive 
         mode the motors are supposed to be in. There are four modes: both forward, both 
         reverse, right forward left reverse, and left forward right reverse.
        *There are two directional control pins for each motor
        *The arduino sets the directional pins high or low based on the drive mode.
        *The arduino sets the right and left motor speeds based on the speeds retrieved 
         from the bluetooth module.
   
##   Power
     The entire system is powered from 8 AA batteries. These batteries produce a little 
     less than 12V when strung together in series. The Motor driver has an internal voltage 
     regulator that converts the 12V down to 5V, this 5V is used to power the arduino and 
     subsequently the H6-06 bluetooth module. If more than 12V were to be supplied to the 
     regulator on the motor driver, then a jumper would have to be removed and the 5V out 
     pin from the motor driver would have to be used as a 5V in pin to power the logic 
     elements within the motor driver. This can be better seen in the picture below.
##   Motor Driver
![L298n motor driver](http://www.fut-electronics.com/wp-content/uploads/2015/11/L298N_Motor_Driver_Connections.jpg).
    
     This motor driver is very simple and the code I used for it is directly from my ECE303 
     project. The code for it can be found here: 

[motor driver code](https://github.com/campbeb6/ECE387_Midterm/blob/master/my_code/midterm_arduino/motor_driver.ino)
     
     The image above shows how the motordriver is interfaced with its respective hardware:
     *The batteries connect to "driver power input" and ground
     *The "5V our or logic in" connects to the vin pin on the arduino
     *Outputs A and B hook up to DC motors
     *The jumpers on "Enable A and Enable B" are removed, and the revealed pins are
      connected to the speed pins on the arduino.

     A nice tutorial on this motor driver is attached below:
    
[l298n tutorial](http://www.instructables.com/id/Control-DC-and-stepper-motors-with-L298N-Dual-Moto/)
        