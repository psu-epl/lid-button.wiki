Now that everything is attached to the board, you need to program the microcontroller instead of having it cycle through no ops. The central PC in the LID has both the software and hardware needed to program your board. There is a debug board connected to this PC with a cable that fits your debug pins on the LID Button. You will need this in order to communicate with your LID Button from the computer.

Start off by connecting your board to the programmer by inserting the cable into the debug pins on the board. You will also need to confirm that the programmer is turned on by flipping the switch located on the board. Your LID Button also needs to have power. You can either power the device from the programming board, an external supply, or from a battery.

![Picture of cable](https://github.com/psu-epl/lid-button/blob/master/Pictures/PluggedInBoard.jpg)

We will be using Kiel, an open source compiler and programmer for this task. Open Kiel from the desktop.

You will need to find the project LIDButton and open it by going to file, open. This will have all the libraries and code you need to program the board. You need to build the code before it can be used for the microcontroller. Click the button to build the project, the code will be checked for errors and upon success will compile. Once built you can program the code to your board. Next you need to push the compiled code to the microcontroller. Next to build button is the button you will need to program the board. Simply click the program button and the microcontroller will start being programmed. If you get an error that the m-cortex device is not found, make sure your board is seated fully on the cable and power is on to both the programmer and your LID Button. These buttons are show below to build and program.

![Picture of kiel](https://github.com/psu-epl/lid-button/blob/master/Pictures/ProgramHelp.jpg)

For reference, the code is also saved here and can be seen [here](https://raw.githubusercontent.com/psu-epl/lid-button/master/Code/main.c)

Once your board cycles the LED, it is done programming and you may disconnect it from the computer. Now you want to confirm by doing a [final board test](https://github.com/psu-epl/lid-button/wiki/Final-Board-Test) for your completed board. This will ensure that the board is functioning properly.