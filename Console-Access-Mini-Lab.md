# Objectives

* Work through a real switch and connect knowledge from CISO Packet Tracer to a physical switch

## Lab Process

*  **Console into Catalyst Switch using Putty**

    1. Plug power cord into outlet and into switch.
    2. Plug light blue serial console cable into the port and into the USB of your computer.
    3. Open putty on your computer and go to Serial under Connection. Enter the following:
        1. Serial Line to connect: COMx (where x is the port shown in device managers)
        2. Bits per sec: 9600
        3. Data bits: 8
        4. Stop bits: 1
        5. Parity: none
        6. Flow control: none
    4. Then in the Session category select Serial as the connection type and enter your serial line, COMx. Click open and hit enter.

We had an issue where our switch had a password set to enter privileged mode so we had to follow the following section before continuing properly


* **Reset Switch**
    1. Hold the mode button and power on the switch.
    2. After roughly 15 seconds you will see an output that discusses the flash filesystem.
    3. This means you are in recovery mode. 
    4. Firstly enter 'flash_init' which will mount the flash file system
    5. Once that is completed enter 'dir flash:' which will display the contents of the flash
    6. In here delete both the config.text and vlan.dat file by entering 'del flash:x' where x is the filename. 
    7. After completing this enter boot and the switch will boot to the factory state. If prompted for entering setup type 'N'

* **Clear Current configuration**
    1. Enter 'enable' to enter privileged
    2. Enter 'write erase' which erases the NVRAM file system and removes all files. Confirm when prompted
    3. Enter 'reload' and enter 'no' if prompted to save the configuration. Confirm if prompted
    4. Say 'no' if prompted to use setup wizard.

* **Show Configuration**
    1. Enter privileged mode and run 'show run'
    2. Look over the default configuration
    3. Change the hostname by entering 'hostname x' where x is the hostname
    4. Run 'show run' to see the updated hostname.



## Important Aspects to Remember

* **Console access to Cisco MLS**
    * To open the console we will use Putty.
    * After the switch has been powered on and connected to the computer open the device manager.
    * In device manager drop-down Ports and look for 'USB Serial Port(COMx)' x is a number that varies. In our case it was COM3
    * Open Putty and under connection select serial. 
    * Enter the following into the serial section:
        * 'Serial Line to Connect: COMx' where x is the corresponding value shown in the device manager
        * 'Bits per sec: 9600'
        * 'Data bits: 8'
        * 'Stop bits: 1'
        * 'Parity: None'
        * 'Flow control: none'
    * Then in session choose serial as the connection type.
    * Enter your serial line, COMx.
    * Press open and hit enter. You will now have access to the Cisco MLS
* **Clear configuration from Cisco Catalyst**
    * The first step is to enter privileged - config mode by entering 'enable'
    * Then write 'write erase' to erase the NVRAM file system and remove all files. Confirm if prompted
    * Enter, 'reload' and if prompted enter 'no' when asked to save the configuration. Confirm if prompted
    * If prompted to run setup wizard during reboot enter 'no'