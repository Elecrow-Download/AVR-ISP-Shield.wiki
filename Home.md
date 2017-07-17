Did you know your Arduino can burn bootloaderds onto Atmega chips, turning them into Arduino compatible microcontrollers. It required a breadboard and a whole mess of jumper wires but we've just made it a ton easier on you with the AVR ISP sHIELD!

It is very easy to use.Just following the Arduino tutorial,you can turn your Atmega chips to Arduino compatible microcontrollers or change the bootloader of the Arduino boards. Such as you can turn the Crowduino to a Arduino UNO board.

![](https://www.elecrow.com/wiki/images/thumb/5/5d/AVR_ISP_Shield.jpg/400px-AVR_ISP_Shield.jpg)

Usage

1.Plug AVR ISP Shield onto the Arduino/Crowduino. Connect the board to PC using USB cable.

![](https://www.elecrow.com/wiki/images/thumb/f/fa/AVR_ISP_Shield1.jpg/400px-AVR_ISP_Shield1.jpg)

2.Upload the ArduinoISP fireware (in Examples) to your Arduino board,（File>examples>ArduinoISP).

![](https://www.elecrow.com/wiki/images/thumb/b/b3/AVR_ISP_Shield4.jpg/400px-AVR_ISP_Shield4.jpg)

3.Select the items in the Tools> Board and Serial Port menus that correspond to the board you are using as the programmer(not the board being programmed).

![](https://www.elecrow.com/wiki/images/thumb/6/6d/AVR_ISP_Shield5.jpg/400px-AVR_ISP_Shield5.jpg)

![](https://www.elecrow.com/wiki/images/thumb/4/44/AVR_ISP_Shield6.jpg/400px-AVR_ISP_Shield6.jpg)

4.Upload the ArduinoISP sketch.

![](https://www.elecrow.com/wiki/images/thumb/7/7b/AVR_ISP_Shield7.jpg/400px-AVR_ISP_Shield7.jpg)

5.Plug the atmega328P-PU IC into the IC holder of the AVR ISP shield, please be careful about the direction of the atmega328 or Wire your Arduino board to the target as shown in the diagram below.

![](https://www.elecrow.com/wiki/images/thumb/8/80/AVR_ISP_Shield2.jpg/400px-AVR_ISP_Shield2.jpg)

![](https://www.elecrow.com/wiki/images/thumb/1/13/AVR_ISP_Shield3.jpg/400px-AVR_ISP_Shield3.jpg)

7.Select the item in the Tools> Board menu that corresponds to the board on which you want to burn the bootloader(not the board taht you're using as the programmer). See the board descriptions on the environment page for details. For example: Burn the bootloader to the Arduino UNO.

![](https://www.elecrow.com/wiki/images/thumb/4/44/AVR_ISP_Shield11.jpg/400px-AVR_ISP_Shield11.jpg)

Burn the bootloader to the Crowduino Leonardo.

![](https://www.elecrow.com/wiki/images/thumb/c/c8/AVR_ISP_Shield8.jpg/400px-AVR_ISP_Shield8.jpg)

8.Use the Burn Bootloader > Arduino as ISP command.

![](https://www.elecrow.com/wiki/images/thumb/c/cb/AVR_ISP_Shield9.jpg/400px-AVR_ISP_Shield9.jpg)

![](https://www.elecrow.com/wiki/images/thumb/8/85/AVR_ISP_Shield10.jpg/400px-AVR_ISP_Shield10.jpg)

9.When burning the bootloader, you will see the LED(PROG) on AVR ISP Shield is blinking, and it will put out when completing the burn.

![](https://www.elecrow.com/wiki/images/thumb/c/c2/AVR_ISP_Shield12.jpg/400px-AVR_ISP_Shield12.jpg)

![](https://www.elecrow.com/wiki/images/thumb/8/80/AVR_ISP_Shield13.jpg/400px-AVR_ISP_Shield13.jpg)









