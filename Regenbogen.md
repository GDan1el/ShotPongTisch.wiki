Mit dem Regenbogen wird für jede LED eine Farbe entsprechend des Farbspektrumns erzeugt. Der Farbdurchlauf wird im HSV Farbraum durchgeführt. Die Sättigung S und die Helligkeit V haben immer den Wert 255 (also höchster Wert). Der Farbwert H, welcher den Farbton angibt, wird für jede LED ein wenig erhöht. Somit ensteht enlang des LED Streifens ein kontinuierlicher Farbverlauf.
Die Funktion ist dabei mit den Parametern **currentLED** , **numLED ** und **initH ** parametrisierbar. 
**numLED** ist die Anzahl der LEDs auf dem Streifen. **currentLED** ist die Position der LED auf dem LED, für die in diesem Durchlauf der Farbwert berechnet werden soll. Mit diesen beiden Parametern lässt sich der Regenbogen so erzeugen, dass der Übergang am Ende und Anfang stetig ist. Also die Farbe der letzten LED geht smooth in die der ersten LED über. **initH** bestimmt den Farbwert für die erste LED. Damit lässt sich quasi die Startfarbe des Regenbogens erzeugen.


    `    CHSV rainbow_at_led(int currentLED, int numLED, uint8_t initH) {
      // erstelle einen Regenbogeneffekt und gebe die Farbe an der Stelle currentLED zurück
      // Berechne die Schrittweite für den H Anteil der Farbe
 
      float H = 256.0/numLED*currentLED + initH;  // Achtung auf Division nur mit Integern -> nur      Ganzzahldivision, 256.0 erzeugt einen Float in der Gleihcung und deshalb wird eine Float Division gemacht
      if (H >= 256.0) {
        H -= 256.0;
      }
      //Serial.println("LED " + String(currentLED) + ": " + String(H));
      return CHSV(uint8_t(H), 255, 255); // für die aktuelle LED den H Anteil bestimmen, S und V auf max
    } ` 


die Funktion gibt für die Eingabeparameter due CHSV Farbe der LED currentLED zurück. Diese kann direkt in ein CRGB Array gespeichert werden. Die Konvertierung zw. RGB und HSV Farbraum macht die FastLED Bbliothek.

mit einer Schleife über alle LEDs in einem Streifen lässt sich ein wunderschöner blumiger Regenbogen erzeugen:


    'for (int i=0; i<LED_NUM_INFINITY; i++) {
        CHSV hsv = rainbow_at_led(i, LED_NUM_INFINITY, 0);
        led_main_inf[i] = hsv;
    
    }`

Mit dem Parameter **initH** lässt sich ein durchlaufender Regenbogen erzeugen:
In jedem Programmdurchlauf wird ein Regenbogen mit **initH** erzeugt. Im nächsten Programmdurchlauf wird dann initH um einen Wert erhöht und so der Farbwert am Anfang des LED Streifens geändert. So entsteht der laufende Effekt.

   `uint8_t update_LED_rainbow(uint8_t deltaH, uint8_t lastH) {
      for (int i=0; i<LED_NUM_INFINITY; i++) {
        if ((lastH+deltaH)<=255) {
          // wenn die H Komponente im nächsten Schritt noch im Bereich 0-255 liegt
          led_main_inf[i] = rainbow_at_led(i, LED_NUM_INFINITY, lastH+deltaH);
          led_slave_inf[i] = rainbow_at_led(i, LED_NUM_INFINITY, lastH+deltaH);
        } else {
          // wenn das nächste H einen Wert größer 255 (>=256) hätte
          // übergib den Wert der Summe, der den "Überlauf" darstellt
          led_main_inf[i] = rainbow_at_led(i, LED_NUM_INFINITY, (lastH+deltaH)%255); 
          led_slave_inf[i] = rainbow_at_led(i, LED_NUM_INFINITY, (lastH+deltaH)%255);
        }
    
      }
  
      uint8_t nextH = lastH+deltaH;

      if (nextH > 256) {
        // wenn nextH 255 übersteigen sollte, dann gib den Übertrag zurück
        nextH = nextH%255;
      }
      //Serial.println("nextH = " + String(nextH));
      //Serial.println("=================================");
      return nextH;
    }`

**deltaH** gibt die Schrittweite an, mit der sich die Startfarbe ändert. Damit lässt sich unter Anderem die Geschwindigkeit des Durchlaufs einstellen. **lastH** ist der Farbwert des letzten Durchlaufs und wird von der Funktion zurückgegeben. Der muss dann im nächsten Programmdurchlauf wieder der Funktion übergebene werden.

So sieht dann der Code in der main-Funktion aus

`   // berechne die LED Arrays mit Regenbogen neu
    lastH = update_LED_rainbow(DELTA_H, lastH);`
