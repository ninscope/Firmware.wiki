Please follow the following instructions to program the firmware image to the DAQ : 

- Download and Install de cypress EZ-USB FX3 SDK ( https://www.cypress.com/documentation/software-and-drivers/ez-usb-fx3-software-development-kit )
- Or Download the USB Control Center [here](https://github.com/myriadrf/RASDR/tree/master/host/CyControl).
- Set the K1 jumper from open.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1open.png)
- to close.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1close.png)
- Connect the USB cable to your computer.
- Start the Cypress Control Center utility.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControl.png)

Select the device and select Program->FX3-I2C EEPROM from the menu.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControlProg.png)

-Select the firmware image you downloaded from the github.
https://github.com/ninscope/Firmware/blob/master/NINScope_1.0.03.img .
