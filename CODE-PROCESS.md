### 1. TEST BUTTON-SERVO

We declare the variables and state the function: SERVO

    #include <Servo.h>
    Servo myservo;
    int pos = 0;    // variable to store the servo position

We declare attach the SERVO at pin 9 and state the pin 12 as an INPUT_PULLUP (button):

    void setup() {
      myservo.attach(9);  // attaches the servo on pin 9 to the servo object
      pinMode (12, INPUT_PULLUP);
      Serial.begin(9600);
    }

The button state is analyzed by digitalRead(12). When is pressed (r==0), the servo will go from the position 5 to 175:

    void loop() {
       int r = digitalRead(12);        
       Serial.println(r);                             
       myservo.write(5); 
           
      if (r == 0) {                   
          myservo.write(175);           
          delay(3000);            
      }                    
    }



### 2. TEST SERVO-POTENTIOMETER
[Code](https://github.com/Casas96/projecteArduino/blob/master/Test_servo_potenciometre.ino)

We declare the variables and state the function: SERVO

    #include <Servo.h>
    Servo myservo3;

We declare attach the SERVO at pin 10 with position 70 and declare pin A1 as an INPUT element (pot.)

    void setup() {
      Serial.begin(9600);
      myservo3.attach(10);
      pinMode(A1, INPUT);
      myservo3.write(70);
    }

We read the pot values as “r” and map it to normal values for the servo (normal values are 10-170). We give to the servo the values we receive from the pot:

    void loop() {
      int r = analogRead(A1);
      int a = map(r, 0, 1023, 10, 170);
      Serial.println(a);
      myservo3.write(a);
    }


### 3. TEST catapult code - BUTTON
[Code](https://github.com/Casas96/projecteArduino/blob/master/test_catapult_code_button.ino)

**Referees to the first idea of [Flow diagram](https://github.com/Casas96/projecteArduino/wiki/FLOW-DIAGRAMS):** 

We declare the variables and state the functions SERVO

    myServo1 = Servo 

Also creat the variable boto (button) with value 0

    #include <Servo.h>
    Servo myservo1;
    Servo myservo2;
    int boto = 0;

Attach SPRING SERVO at position 9 and TRIGGER SERVO at 6. 
Declare button pin = 12

    void setup() {
      Serial.begin(9600);
      myservo1.attach(9);  // attaches the servo on pin 9 to the servo object
      myservo2.attach(6);
      pinMode (12, INPUT_PULLUP);
      myservo1.write(2);
      myservo2.write(10);
    }

_Button’s first click_: the spring loads and waits for a second click. 
_Button’s second click_: The trigger opens and catapult shoots. 

    void loop() {
      int b1 = digitalRead(12);
      Serial.println(b1);
      if (b1 == 0 && boto == 0) {
        myservo1.write(120);
        b1 = 1;
        boto = 1;
        delay(500);
      }

      if (b1 == 0 && boto == 1) {
        myservo2.write(90);
        boto = 0;
        delay(2000);
        myservo1.write(2);             
        delay(2000);
        myservo2.write(10);          
      }
    }

### 4. TEST LED - sound SENSOR
[Code](https://github.com/Casas96/projecteArduino/blob/master/test_led_sound_sensor.ino)

We declare the pin 13 as an output (led)

    void setup() {
    Serial.begin(9600);
    pinMode(13, OUTPUT);
    }

We read the pin 7 (sound sensor) as a digital: so it will detect or SOUND or NO-SOUND. If sound is detected LED turns on.
 
    void loop() {
      int a = digitalRead(7);
      Serial.println(a);
      if(a==0){
        digitalWrite(13, HIGH);
        delay(500);
    }else{
        digitalWrite(13, LOW); 
    }

### 5.TEST permanent ROTATING SERVO
[Code](https://github.com/Casas96/projecteArduino/blob/master/Test_permanent_rotating_servo.ino)

We declare the variables and state the function: SERVO
Also create the variables that will determine the position and velocity/increment of the servo.

    #include <Servo.h>
    Servo myservo;
    int increment = 1;
    int pos = 90;

Attach the servo at pin 3 with position pos (int declared with value 90):

    void setup() {
      myservo.attach(3);
      myservo.write(pos);
    }

Every second, the servo will write the value POS. 
Value POS is now determined as a value which will go adding the variable INCREMENT (assigned value1). Therefore, every time the SERVO reads POS, it will be one number more.
If the SERVO overpasses the value 170, as it’s a 180ºC servo, and it cannot go further, we change the sign of INCREMENT making the servo go back to the value 10. If it goes under 10, it changes the sign again.

    void loop() {
      if (millis() % 100 == 0) {
        myservo.write(pos);
        pos = pos + increment;
        if (pos > 170) {
          increment = -increment;
        }
        if (pos < 10) {
          increment = -increment;
        }
      }
    }

**HAVING ALL THESE CODES UNDERSTOOD, WE WERE ABLE TO PROGRAM DE [FINAL CODE](https://github.com/Casas96/projecteArduino/wiki/FINAL-CODE) JOINING DIFFERENTS PARTS OF THE CODES EXPLAINED ABOVE.**
