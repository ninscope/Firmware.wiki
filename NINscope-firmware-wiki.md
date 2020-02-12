[ [Hardware](https://github.com/ninscope/Hardware/) ]
[ [Firmware](https://github.com/ninscope/Firmware/wiki/NINscope-firmware-wiki) ]
[ [Software](https://github.com/ninscope/Software/wiki/NINscope-Software-Wiki) ]


*Note specific instructions to follow in case firmware programming fails in <a href='#windows-10-issues'>Windows10</a>.*

Please follow the instructions to program the firmware image to the DAQ : 

- Check the [hardware wiki]( https://github.com/ninscope/Hardware/wiki/7.-How-to-modify-the-UCLA-DAQ-for-use-with-NINscope) on how to modify the UCLA DAQ for use with the NINscope. 
- Ensure switches on SW3 are set correctly ( 1 - ON , 2 - ON , 3 - ON , 4 - OFF).
- Download and install the Cypress EZ-USB FX3 SDK ( https://www.cypress.com/documentation/software-and-drivers/ez-usb-fx3-software-development-kit )
- **OR** [download](https://github.com/myriadrf/RASDR/tree/master/host/CyControl) the USB Control Center for Windows.
- Set the K1 jumper from open...

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1open_.png)
- to closed.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1close_.png)
- Connect the DAQ to your computer.
- Start the Cypress Control Center utility.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControl.png)

Select the device and select Program->FX3->I2C EEPROM from the menu.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/CyControlProg.png)

- Select the firmware image you downloaded from Github.

- A status bar will display "Programming of I2C EEPROM Succeeded" if the image is successfully programmed. Note that this make take up to a minute.
  
- Set the jumper K1 to open again and re-connect the USB cable.

![](https://scope.nin.knaw.nl/wp-content/uploads/2019/03/DAQ_K1open_.png)

## Windows 10 issues

Important Notice: if you do not have the Cypress SDK installed you may run into issues with the DAQ not being recognized and inability to upload the firmware in Windows 10. To solve this do the following: 

1. Connect your DAQ with the K1 jumper set to allow firmware programming
2. In Windows Device Manager go to Other Devices. You will notice that a 'WestBridge' device is found when you connect the DAQ. Install the drivers found [here](https://github.com/myriadrf/Windows-drivers/tree/master/WinDriver_LimeSDR-USB).
3. Once the driver is installed when connecting the DAQ, you should see the Cypress FX3 USB BootLoader Service listed under Universal Serial Bus-contollers.
4. Open the Cypress Control Center utility to upload the new firmware and afterwards don't forget to set the K1 jumper back to the right orientation.
  