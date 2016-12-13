We declare the variables and state the function: SERVO
Unsigned long will allow us to save time in a variable.

    #include <Servo.h>
    Servo myservo1;
    Servo myservo2;
    Servo myservo3;
    Servo myservo4;
    unsigned long now;
    int pos = 90;
    int increment = 1;

Attach SERVOS and write initial positions.

    void setup() {
      Serial.begin(9600);
      myservo1.attach(9);  
      myservo2.attach(6);
      myservo3.attach(10);
      myservo4.attach(3);

      myservo1.write(2);
      myservo2.write(10);
      myservo3.write(53);
      myservo4.write(pos);
    }
    
Read PIN 7 (sound sensor) and read positions servos MYSERVO1 and MYSERVO3:

    void loop() {
      int a = digitalRead(7);
      int b = myservo1.read();
      int c = myservo3.read();

Every 100ms the position of MYSERVO.4 will grow one number It wil go turning from 170 to 0 and viceversa.

      if (millis() % 100 == 0) {
        myservo4.write(pos);
        pos = pos + increment;
        if (pos > 170) {
          increment = -increment;
        }
        if (pos < 10) {
          increment = -increment;
        }

If Computer has read MYSERVO1==2 and MYSERVO3==53, then MYSERVO1 writes 100 (charges or tenses the spring) and MYSERVO2 (dispenser) will write 155, release an M&M, and go back to position 53.
NOW acquires the value of the current millis. 

        if (b == 2 && c == 53) {
          myservo1.write(100);
          myservo3.write(155);
          delay(2000);
          myservo3.write(53);
          delay(1000);
          now = millis();
        }

If 30 sec have passed and nothing has happened since the last action, the SPRING SERVO will go back to position 5 and the code will stop.

         if (millis() - now > 30000 ) {
          //30 seconds elapsed
           myservo1.write(5);
           delay(5000);
        }

If SPRING SERVO is higher than 95 and DISPNSER SERVO is 53, it will means that the spring is fully charged and the dispenser has released an M&M. Now, if the user makes a noise (shouts)  MYSERVO2 (trigger) will release and shoot the catapult.

         if (b > 95 && a == 0    && c == 53) {
           myservo2.write(90);
           delay(2000);
           myservo1.write(2);               
           delay(1000);
           myservo2.write(10);
           delay(1000);

         }

Code: [Here](https://github.com/Casas96/projecteArduino/blob/master/Definitiu.ino)
### FRITZING DIAGRAM

![](https://scontent-mad1-1.xx.fbcdn.net/v/t35.0-12/15536760_10211655121516271_1717275274_o.png?oh=763652fa4f55b601531d5fa3d2b6966f&oe=585230A0)
