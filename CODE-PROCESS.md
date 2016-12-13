### TEST BUTTON-SERVO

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
