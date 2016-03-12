#Arduino to Processing
##   Serial
In order to communicate with the PC, I had to interface the H6-06 bluetooth 
module with the arduino serial library. I have not had much experience with
this library, so I borrowed some of the code from the MultiSerialMega example
that is on the arduino website, as well as built into to the arduino ide.
This example can be found here: 
[Arduino Serial Example](https://www.arduino.cc/en/Tutorial/MultiSerialMega)

#Arduino to Motor Driver
##   DigitalWrite and AnalogWrite
To integrate the arduino with the motor driver, the simplest of mehtods had
to be used. This is due to the fact that the motor driver only took 4 5V digital
values for direction control, and 2 0-5v analog values for speed control. Since 
these are the most basic arduino methods, I already had knowledge of them coming
in to this project. The motorDriver methods I used I had actually already created
last semester in my ECE303 project, and I was able to adapt them to use for this 
project. Also, the analogWrite() method takes an 8-bit integer (0-255) to represent
the voltage between 0 and 5V. This worked nicely with my Serial code because the 
serial sends and recieves data 8-bits (1 byte) at a time. 
Resources: 
[analogWrite()](https://www.arduino.cc/en/Reference/AnalogWrite)
[digitalWrite()](https://www.arduino.cc/en/Reference/DigitalWrite)
