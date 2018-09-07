# Led Birthday Blowout candles
Birthday candles are the most important part of a birthday cake.Candles are sometimes dangerous because in indoor location there is possibility of a fire accident or children might burn their hands while playing with them.The project is based on fire safe led birthday candles which can be put off when air is blown like real candles and followed by a melodious happy birthday song.
## WORKING
The prototype consists of two printed circuit boards on one another.The bottom board consists microcontroller,buzzer,bluetooth and hardware components.The top board consists of leds arranged in the form of matrix and a thermister in contact with the power resistor.When power supply is given,the leds start flickering like real world candles and after some time the power resisitor and thermistor start heating such that when air is blown due to temperature difference in the thermistor the leds turn off and buzzer starts playing happy birthday song.The number of leds can be controlled by bluetooth and mobile device depending upon the age of that person
## HARDWARE USED
### 1.LEDS
* in this project 24 3mm leds are used and are arranged in matrix order.The leds are flickered using pwm(pulse width modulation) from the microcontroller.
### 2.Microcontroller
* It is the most important part of the project.In this project Msp-430 16-bit microcontroller is used
### 3.Bluetooth
* The number of leds depending upon age of that person is controlled wirelessly using bluetooth and mobile device.In this project rn-42 bluetooth module is used.
### 4.buzzer
* In this project buzzer is used to play happy birthday song as soon as the led candles turn off.
### 5.Thermistor
* Thermistor is used in this prototype to get the temperature difference when air is blown and to turn off candles if the temperature exceeds its threshold.
### 6.Resistors,capacitors and transistors
* The circuit is complex as there are somany leds and other peripherals are present so,the power calculations are made accurately and circuit is designed with minimal damage.
### 7. power supply
* The operating voltage of the microcontroller is 3.3v.Therefore,5v supply is converted to 3.3v using lm1117 ic.
## PCB DESIGN and fabrication
The circuit is designed in the form of schematic in eagle cad software.The schematic is divided into two boards(bottom board and top board and board layouts of the boards are designed individually.Finally gerber files are generated for board layout and sent to local pcb vendor who will manufacture the pcbs
![top](https://user-images.githubusercontent.com/37603626/45219768-a61eb100-b2c9-11e8-8f22-1410eac28f3a.jpg)

![bottom](https://user-images.githubusercontent.com/37603626/45219774-a9b23800-b2c9-11e8-98ef-687af7563d8b.jpg)
![top-b](https://user-images.githubusercontent.com/37603626/45219782-b20a7300-b2c9-11e8-8ddc-aafc6a14100b.jpg)
![untitled](https://user-images.githubusercontent.com/37603626/45219806-bafb4480-b2c9-11e8-929f-daad3d933d4a.jpg)
## FIRMWARE
The microcontroller is programmed using energia software which is similar to arduino ide
## Mobile app
The app is developed using mit app inventor to control number of candles wirelessly using bluetooth