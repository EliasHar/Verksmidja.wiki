#### 3.1
1. spurningar
* Helsti munurinn er að Graphical LCD er með mun stærri grid og fleiri pixla og getur þá líka display-að texta en er betra að nota í myndir og tákn, einnig eru þeir LCD dýrari, erfiðari að nota og með mun fleiri pinna sem einfaldar ekki LCD skjáinn.
* Það sem RS pinninn gerir er þetta: TheRS pin lets the microcontroller tell the LCD whether it wants to display that data (as in, an ASCII character) or whether it is a command byte (like, change posistion of the cursor). (copy paste)
* Því annars er allt í floating state.
* 16x2 eða 32 stafir
* Ég er ekki að sjá afhverju í textanum, það segir bara að það sé hægt að nota 4 data pins í stað 8 og eini gallinn við það er hraðinn sem skiptir ekki máli
2. [Kóði](https://github.com/EliasHar/Verksmidja/blob/master/Verk2/ArduinoKodi/verk3.1.ino)
3. [Youtube linkur á verklega](https://youtu.be/agVpLl5vakY)
#### 3.2
1. Spurningar
* Flestir DC mótorar eru einfaldir og snúast bara, Stepper Motor eru frekar fyrir nákvæmari hreyfingar og getur því stjórnað hraða og precise positioning
* Servo mótorar eru innbyggðir með control board sem þurfa þá signal frá fjarstýringu og hafa oftast takmarkaða hreyfingu og geta verið mjög nákvæmir upp á gráðuna en sumir geta það ekki en geta þá frekar stjórnað hraða betur
* Með því að snúa við + og -. Ef hann snýst til vinstri þegar hann er + | -, þá fer hann til hægri þegar þú ert með - | +
* Transistor tekur lítið magn af rafmagni og magnar það upp eða margfaldar það
* Einfaldlega er munurinn að NPN kveikir á sér þegar það fer rafmagn í gegnum hann en PNP kveikir á sér þegar það er ekkert rafamagn
2. [linkur á tinkercad](https://www.tinkercad.com/things/2byOFistYt3)
3. Fleiri spurningar
* Til þess að stjórna strauminum eða með öðrum orðum, hraðanum á motorinum
* Við notum viðnám fyrir transistor, transistorinn er það sem heimilar þer að gera annaðhvort litinn straum eða stórann semsagt að láta Motor snúa hratt eða hægt, diode passar að rafmagn fari í eina átt
4. [Youtube linkur á verklega verkefnið](https://youtu.be/T7UdL6V_L4Q)
#### 3.3 
1. Brauðbretti
* [Tinkercad](https://www.tinkercad.com/things/00OPeL199MW)
* [Verklega](https://youtu.be/4ezZI3R72Yw)
2. Spurningar
* stjórna áttinni á strauminum
* D er fyrir díóðu
* Hann sendir signal í kubbinn til að skipta um Rás og þá snýst Motor í hina áttina
* Þeir eru fyrir sitthvora rásina
3. Fleiri spurningar
* Þessi væri bestur í lítil verkefni eins og sem við erum að gera til að t.d byrja að læra á þetta því þeir eru einfaldir, algengastur og ódýrir
* endingameiri Motor og kostar meira, samt svipaður og hinn.
* Þessi er nákvæmari en hinir og myndi ég nota hann t.d í handlegg eða eitthvað svipað í robot t.d.