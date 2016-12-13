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
