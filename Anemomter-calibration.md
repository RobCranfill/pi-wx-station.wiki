The Arduino code from 
https://how2electronics.com/interfacing-anemometer-npn-pulse-output-with-arduino/
seems to be saying

`meters_per_second = (Count * 8.75) / 100;`

 which is to say

`meters_per_second = Count * 0.0875;`

Right? I think that `debounceDelay = 1000` is the sampling time, 1 second. 
***

sample.ino
```
#include <LiquidCrystal_I2C.h>

LiquidCrystal_I2C lcd(0x27,16,2);  // set the LCD address to 0x3F for a 16 chars and 2 line display
 
unsigned long lastDebounceTime = 0;  // the last time the output pin was toggled
unsigned long debounceDelay = 1000;    // the debounce time; increase if the output flickers
 
int pinInterrupt = 2;
 
int Count = 0;
 
void onChange()
{
  if ( digitalRead(pinInterrupt) == LOW )
    Count++;
}
 
 
void setup()
{
  Serial.begin(115200); //Initialize serial port
  pinMode( pinInterrupt, INPUT_PULLUP);// set the interrupt pin
 
  //Enable
  attachInterrupt( digitalPinToInterrupt(pinInterrupt), onChange, FALLING);
 
  lcd.init();
  lcd.clear();         
  lcd.backlight();      // Make sure backlight is on
  lcd.setCursor(3, 0);
  lcd.print("Anemometer");
  delay(3000);
  lcd.clear();
  
}
 
void loop()
{
  if ((millis() - lastDebounceTime) > debounceDelay)
  {
    lastDebounceTime = millis();
    
    Serial.print((Count * 8.75)/100);
    
    lcd.setCursor(0, 0);         
    lcd.print("Wind Speed");
    lcd.setCursor(0, 1);
    lcd.print((Count * 8.75)/100);
    
    Count = 0;
    
    Serial.println("m/s");
    
    lcd.print("m/s");
  }
  delay(1);
}
```
