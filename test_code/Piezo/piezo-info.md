### Piezo buzzer test code
This is only for testing or getting started this is not the actual program!
1. flash `test_code/Piezo/piezo.ino` onto your Arduino and make sure the wirig is correct:

| PIN | Arduino pin |
| --- | --- |
| Piezo minus (-)| Arduino GND |
| Piezo plus (+) | D9 |

![The photo can't load but above this you see how to connect it.](Piezo_circuit.jpg)

#### What is `tone()`?
`tone()` is how we tell our piezo witch pitch to play, measured in Hertz (Hz). To change it, you can adjust the numer in `tone(piezoPin, 800)` try changing `800` to another number and hear the difference! If you want to make the beep longer or shorter, you can change the duration in `delay(100)`.

