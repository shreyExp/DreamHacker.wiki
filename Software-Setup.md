## Software Setup

### Back End

1. Use SSH, VNC or a monitor and a keyboard to login to raspberry pi.
    - To use ssh use ```ssh pi@raspberrypi.local```
2. Install the audio player mpg123
    - ```sudo apt install mpg123```
3. Clone the repository somewhere in the Raspberry Pi.
     - ```git clone https://github.com/shreyExp/DreamHacker.git```
4. Enter into the DreamHacker Repository
     - ```cd DreamHacker/```
5. Run cmake to generate the `Makefile`
     - ```cmake .``` 
6. Run make to compile the program
     - ```make```

### Front End
For front end check the relevant wiki page.