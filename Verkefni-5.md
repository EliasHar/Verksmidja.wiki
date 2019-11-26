* **5.1** Pushbutton [Myndband](https://youtu.be/38-H8bf2wWk) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/DigitalInputPushbutton.ino)
    * Ef viðnámið er tengt í 5V er alltaf kveikt á ljósinu
    * Ef pinni 2 er ekki tengdur í jörð er það í floating state og það virkar ekki
    * Þá þarf að svissa HIGH og LOW í if og else
* **5.2** Potentiometer [Myndband](https://youtu.be/7qymtecPs9s) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/Potentiometer.ino)
    * Arduino er með 10 bita ADC sem þýðir það getur notað 1024 mismunandi stig. ADC breytir úr Analog í Digital. Í þessu verkefni notaði hann gildin úr potentiometernum.
    * Þá gerist ekkert mikið nema þú færð max ADC values
* **5.3** Serial monitor [Myndband](https://youtu.be/vdhZhjP3r0M) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/SerialMonitor.ino)
    * 9600 baud sýnir hversu mörg bit á sek
* **5.4** Photoresistor [Myndband](https://youtu.be/SMnjJP19P_0) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/PhotoResistor.ino)
    * 0, 1023 fyrir bilið sem það fær og breytir því í 0 til 255 fyrir ljósið af því það notar 0 til 255
* **5.5** Ultrasonic Distance Sensor Það vildi ekki virka svo það er ekki myndband [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/DistanceSensor.ino)
    * Er í kóðanum sem er fyrir ofan.
    * Lætur bíða áður en það er sent pulse, default er 1 sek.
* **5.6** Mood Cue [Myndband](https://youtu.be/tTIy-blr-2g) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/Mood_Cue.ino)
    * Þeir eru notaðir til að slétta spennuna. ef þeir eru settir vitlaust í geta þeir sprungið
    * Servo skoðar eftir pulse hverjar 20 ms og flestir fara bara upp í 180° með 2ms pulse
* **5.7** Light Theremin [Myndband](https://youtu.be/62hBL0m8tXg) [Kóði](https://github.com/EliasHar/Verksmidja1/blob/master/ArduinoKodi/Light_Theremin.ino)
    * Duty Cycle er hversu lengi það er slökkt/kveikt, þá ef það er 50% duty cycle er það á helmingin af tímanum og slökkt hinn helminginn. 
    * Hz er cycles per second svo 2 hz er þá tvisvar á sekúndu