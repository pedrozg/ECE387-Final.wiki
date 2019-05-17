Welcome to the ECE387-Final wiki!



**Design Philosophy**

My design for the gymnasium is dedicating to record and track the time that people had worked out.






**Design Diary**

           Day 1
  I need to know how the BarCode scanner works. I read through the user manual, and searching through google. There were nothing found about this type of Scanner for wiring and coding; However, by looking up the user manual, I know how to turn off that annoying buzzer on the scanner.
           

           Day  5
  By search the TXD and RXD pin online, I realized that I need to use "Serial" port to read the data from the scanner. I tried to wire the pin on Arduino UNO digital pin 0 and 1, the only serial port. I don't know why but it seems have some conflict with board and I can not upload it. I guess I need to use Arduino Mega, Cause it have 4 serial port.


           Day  N
  Finally, it's worked on Arduino Mega. Now I need to learn how the QR function. From the serial port reading, it seems the feedback data is consist with a group of number and the amount of those number is decided by the length of String that you put in the QR code. The QR code won't just pop out from the air, and I need build an app for it.


            Day  M
  Looking for tutorial to build a QR code generate app bugs me for a while. It took me a few moment to realize that there are two language for coding Android Studio, Kotlin and Java. Many of the tutorials are using kotlin and I was using java, so if I try to use some of their code, it would cause some problem. I should learn how to convert kotlin to java

           Day M+1
  Well, I got the the app done and improve the UI for little bit. Heading back to the Arduino now .


           Day M+3
  Figure out how to use EEPROM to store some short message like QR code and time on the Arduino. EEPROM is like a Array for message storage,but unlike the array in java, one slot can only store a 0-256 number. It's really giving me a hard time to access it and store the message.

          Day M+4
  Since the pattern of the QR code is "(int)Char+ 13(carriage return)", I can store the time that user had worked out after the carriage return. The "char to int" and "loop for UI" had cause many bugs. Need sometime to debug it.








     



