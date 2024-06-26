## Installation
Install through LEDControl Setup.exe. About 400 MB harddrive space is needed. Matlab Runtime 2024 or Matlab R2024 is requiered.    
After finishing the installation a console should pop, which installs the all necessary tools for the arduino CLI.      
If the installation was succesfull a directory named ArduinoCLI exists under the drive C. If not you need to setup the Arduioni CLI urself:

1. Download Arduino CLI 0.33.0 as mentioned in the above page and extract to 'C:\ArduinoCLI' 
2. Open command terminal from the above location and execute following commands:

>arduino-cli config init --overwrite --dest-file arduino-cli.yaml       
arduino-cli config set directories.data data --config-file arduino-cli.yaml      
arduino-cli config set directories.user user --config-file arduino-cli.yaml      
arduino-cli config set directories.downloads downloads --config-file arduino-cli.yaml     
arduino-cli core install arduino:avr@1.8.3 --config-file arduino-cli.yaml      
## Manual
![2024-06-03 10_20_05-LEDControl](https://github.com/christianhermann/LEDControl/assets/89738195/6a3804eb-14c3-4b87-85df-755832564c9d)
### Connect to Arduino
* Open the connection window through the menu bar: Arduino => Connect      
![2024-06-26 12_00_52-Configure Arduino](https://github.com/christianhermann/LEDControl/assets/89738195/5377e57e-376e-43f9-9297-407b34b43c29)
* Set board to "Mega2560" and the Arduino CLI path to C:\ArduinoCLI. (If you installed the CLI into another directory choose that one)
* Set the COM port to the port belonging to the Arduino. If you don't know the COM Port you can use the list_com_ports.bat script to see all used COM ports on the computer.       
![2024-06-24 17_38_34-list_com_ports](https://github.com/christianhermann/LEDControl/assets/89738195/501d09cc-dfb3-4944-9641-1d2055b1c9f2)
* After setting all the options and pressing submit the programm will connect to the Arduino. If the connection has not been established after one minute an error occured, most likely with the onboard programming of the arduino. To fix this open Matlab R2024 and enter "arduino()" in the console. Wait for a connection to be established. A succesfull connection will be shown through a green light in the connection status top right.
![2024-06-24 17_37_41-MATLAB R2024a - academic use](https://github.com/christianhermann/LEDControl/assets/89738195/609f6cc9-a860-4a55-aa30-59c0bea7d36b)
* Close Matlab and try to connect again.
## Settings
* If for any reasons the pin layout of the arduino unit changes the pin options menu can be used to change the pins used for controlling the LEDs.     
![2024-06-03 10_21_14-LEDControl_PinOptions](https://github.com/christianhermann/LEDControl/assets/89738195/242ed82a-041c-4e11-89cc-e779f4f3fded)

* The displayed LEDs and their data can be changed through the LED_list.csv setting data, which is located under:       
C:\Users\Public\Documents\LEDControl         
![2024-06-03 10_22_01-LEDControl](https://github.com/christianhermann/LEDControl/assets/89738195/c0f5b425-e9e3-45cb-82b5-e849f541d1be)
