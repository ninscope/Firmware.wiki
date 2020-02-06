[ [Hardware](https://github.com/ninscope/Hardware/wiki) ]
[ [Firmware](https://github.com/ninscope/Firmware/wiki) ]
[ [Software](https://github.com/ninscope/Software/wiki) ]

***

# Welcome to the NINscope firmware wiki

Please follow the instructions to program the firmware image to the DAQ : 

- Check the hardware wiki how to modify the UCLA DAQ for use with the NINscope. ( https://github.com/ninscope/Hardware/wiki/7.-Modify-UCLA-DAQ)
- Make sure switches on SW3 are set correctlly ( 1 - ON , 2 - ON , 3 - ON , 4 - OFF).
- Download and Install de cypress EZ-USB FX3 SDK ( https://www.cypress.com/documentation/software-and-drivers/ez-usb-fx3-software-development-kit )
- Or Download the USB Control Center for Windows [here](https://github.com/myriadrf/RASDR/tree/master/host/CyControl).
- Set the K1 jumper from open.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1open_.png)
- to closed.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1close_.png)
- Connect the DAQ to your computer.
- Start the Cypress Control Center utility.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControl.png)

Select the device and select Program->FX3->I2C EEPROM from the menu.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControlProg.png)

- Select the firmware image you downloaded from Github.

- The status bar will display "Programming of I2C EEPROM Succeeded" if the image is successfully programmed. Note that this make take up to a minute. So please be patient.
  
- Set the jumper K1 to open again and re-connect the USB cable.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1open_.png)
  