
**TEST FOR THE GPS TRACKER:**


GPS Tracker Definition: The purpose of this device is to track the location of a person’s possessions or belongings. Tracking devices allow users to implement a safe way to secure or find their possessions. 


**Testing the Adafruit GPS Module Set up with Pi:**
1. First, Set up the Adafruit GPS module and connect USB cable to Pi
If the setup is complete, then the adapter should show up as /dev/ttyUSB*
If problems occur enter sudo lsusb in the command to see the USB devices on your Pi

2. Check to see the type of data coming out of the GPS by entering the command below, followed by a Crtl-C to quit: 
sudo cat/dev/ttyUSB0

If the data is displayed, then press Crtl-C to quit the command
If the problem occurs check for error message, perhaps there is a typo in the command line.
If there is no type,  search for alternative methods to test GPS Data

3.Install software on Raspberry Pi to understand the serial data on the GPA module using ‘GPSD’ 







