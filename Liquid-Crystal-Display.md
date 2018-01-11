# Liquid Crystal Display

LCD Device: JHD162A

1) https://www.amazon.in/gp/product/B00XT53RI0
2) http://silicontechnolabs.in/lcd-display/lcd16x2-yellow (Datasheet link available here)

# Arduino Connection

```
~6 -> Vo

2 -> D7
3 -> D6
4 -> D5
5 -> D4

5v  -> Vdd
GND -> Vss, Rw, K

9  -> A
11 -> E
12 -> Rs
```

# Program

Before upload, install LiquidCrystal library. (Menu: Sketch -> Include Library -> Manage Libraries...)

```
#include <LiquidCrystal.h>

int Contrast=20;

LiquidCrystal lcd(12, 11, 5, 4, 3, 2);

void setup() {
  analogWrite(6,Contrast);
  lcd.begin(16, 2); 
}

void loop() {
  lcd.setCursor(0, 0);
  lcd.print("Hello World!");
  lcd.setCursor(0, 1);
  lcd.print("Baiju Muthukadan");
}
```
