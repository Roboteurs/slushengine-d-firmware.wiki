# Hacking this SlushEngine IO Controller

The IO controller on the SlushEngine Model D is based on an MSP430 micro-controller. This controller was used instead of a general IO expander because it gave us analog features and it can be reprogrammed. This allows for custom implementations. The firmware for the controller can be modified and uploaded to the board. Below is a simple guide to do that. 

### Required Hardware
* A good old original [Launchpad](MSP-EXP430G2 ) 
* A couple jumper cables

### Required Software
* [Energia](http://energia.nu/download/) (Latest version)

### Connecting the Hardware

The MSP430 is programmed through a spy-by-wire interface. This uses two pins called Test(TST) and Reset(RST). On your Launchpad there are some jumpers on the interface connection. Remove all 5 of them. Then connect some Jumpers to the TST and RST pins. You also need to make sure your board and Launchpad have a common ground (USB to the Pi through a host computer is usually non-isolated so that will work!)

Then connect the jumper wires to the test points on the SlushEngine. These are found in the top right of the board. The farthest to the left is the reset(RST) pin. 

### Programming the MSP430

Run Energia and you will see a familiar Arduino interface. We only need to change a few things in order to program the board. 
* tools > port > /dev/ttyACM0 (this may change or might be a COM if your on windows)
* tools > board > MSP-EXP430G2553LP

Now you can upload code to the board. The I2C controller firmware in this repo use the Wire library so no libraries need to be added for the code to work. 