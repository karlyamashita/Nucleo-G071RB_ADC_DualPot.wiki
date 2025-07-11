Welcome to the Nucleo-G071RB_ADC_DualPot wiki!

### Hardware
* NUCLEO-G071RB
* Waveshare Analog [test board ](https://www.waveshare.com/analog-test-board.htm)

### Connection
| Analog Board | NUCLEO_G071RB |
| --- | --- |
ADC1 | CN8-A0
ADC2 | CN8-A1
GND | CN6-GND
VCC | CN6-4 (3.3V)


***

### Timer 15
* Enable Timer 15 `Internal Clock`.
* Enable `auto-reload preload`.
* Set Trigger Event Selection to `Update Event`.<br>
<img width="774" height="520" alt="Image" src="https://github.com/user-attachments/assets/3fbf0826-0981-4a9c-8ac2-7a86722315d6" />

### ADC1 configuration
* Configure ADC1 to use IN0 and IN1. We're going to used Timer 15 to trigger an ADC conversion every 1 ms.<br>
<img width="781" height="642" alt="Image" src="https://github.com/user-attachments/assets/6703c923-32ac-415b-b583-07266a0ab937" />

* Add DMA and change to `Circular`<br>
<img width="765" height="450" alt="image" src="https://github.com/user-attachments/assets/3f46823e-013f-43bf-957a-b5ce86383533" />

* Enable the NVIC<br>
<img width="778" height="283" alt="Image" src="https://github.com/user-attachments/assets/4c1ac5bf-bc10-4303-a217-159c9b61c2ee" />


### USART2
Configure USART2 for Asynchronous. 
* Add DMA and set USART2_RX for `Circular` mode. 
* USART2_TX is `Normal` mode. 
* Enable the NVIC.
<img width="780" height="522" alt="Image" src="https://github.com/user-attachments/assets/cc82c3a6-41bb-4439-ac01-ccc4092e786c" />
<img width="770" height="324" alt="Image" src="https://github.com/user-attachments/assets/865c08b7-a80b-420c-a453-35c74f064f36" />


*** Work in progress ***
