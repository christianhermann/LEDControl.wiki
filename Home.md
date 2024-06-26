## Installation
Install through LEDControl Setup.exe. After finishing the installation a console should pop, which installs the all necessary tools for the arduino CLI.      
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
![2024-06-26 12_00_52-Configure Ardui
![2024-06-24 17_38_34-list_com_ports](https://github.com/christianhermann/LEDControl/assets/89738195/63433722-e06d-4d59-8eeb-6e4a453e551e)
no](https://github.com/christianhermann/LEDControl/assets/89738195/6f158c14-2c68-4e6b-af2c-94cb06c64546)
![2024-06-24 17_37_41-MATLAB R2024a - academic use](https://github.com/christianhermann/LEDControl/assets/89738195/609f6cc9-a860-4a55-aa30-59c0bea7d36b)
## Settings
![2024-06-03 10_21_14-LEDControl_PinOptions](https://github.com/christianhermann/LEDControl/assets/89738195/242ed82a-041c-4e11-89cc-e779f4f3fded)
![2024-06-03 10_22_01-LEDControl](https://github.com/christianhermann/LEDControl/assets/89738195/c0f5b425-e9e3-45cb-82b5-e849f541d1be)
