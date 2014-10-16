*(This is a guide to using the [Freetronics PiLeven](http://freetronics.com/PiLeven) for [I2C communications](http://en.wikipedia.org/wiki/I2c).)*

In the PiLeven's default configuration, the I2C bus from the Raspberry Pi is connected to the Arduino. The connection is made via 3.3V to 5V level shifters.

![PiLeven Block Diagram](images/PiLeven%20Block%20Diagram.png)

The Raspberry Pi can act as an I2C Master, whereas the ATMega328 microcontroller on the Raspberry Pi can act as either an I2C Slave or Master.

# Raspberry Pi as Master

With the Raspberry Pi as the I2C Master, the PiLeven can be an I2C slave. This is an alternative to [Serial Communications](Serial) between the two devices.

## Enabling i2c bus

You have to make some tweaks to the Raspberry Pi configuration in order to enable i2c. These steps are for Raspbian, other distros will have very similar steps.

### Un-blacklist module

Edit the file `/etc/modprobe.d/raspi-blacklist.conf`, look for a line:

    blacklist i2c-bcm2708

... and comment it by adding a # character at the beginning of the line, like:

    #blacklist i2c-bcm2708

### Auto-load modules

Edit the file `/etc/modules` and append this line at the end:

    i2c-dev

### Add your user to the i2c group

Normally only root and members of the `i2c` group can interact with i2c. Add yourself to the `i2c` group by running:

    sudo adduser `whoami` i2c

(``whoami`` is a special command that returns your current username.)

### Load modules now

To make these changes take effect, you can either reboot or you can run this command:

    sudo modprobe i2c-dev

... and then just log out and log back in (this is required so your new group membership will be loaded).

## Writing i2c code

There are various options for software to use on Raspberri Pi for I2C. If you're using Python, a good option is the `python-smbus` package.

If you're using Raspbian, you can install this on your Pi by running

    sudo apt-get install python-smbus

Then you can run Python programs like this:

    #!/usr/bin/env python
    I2C_ADDR = 4
    import smbus
    bus = smbus.SMBus(1)
    bus.write_byte(I2C_ADDR, 6)

This example will attempt to write the byte value `6` to the I2C slave device at address 4.

You can pair the above Python program with the following sketch loaded on the PiLeven:

    #include <Wire.h>

    #define I2C_ADDR 4
    #define LED_PIN 13

    void setup() {
        Wire.begin(I2C_ADDR);
        Wire.onReceive(receiveEvent);
        pinMode(LED_PIN, OUTPUT);
    }

    volatile int blinks = 0;

    void loop() {
        if(blinks > 0) {
            digitalWrite(LED_PIN, HIGH);
            delay(1000);
            digitalWrite(LED_PIN, LOW);
            delay(1000);
            blinks--;
        }
    }

    void receiveEvent() {
        // Read the number of times to blink from the i2c master
        blinks = Wire.read();
    }

In this example sketch, the PiLeven will blinks its LED the number of times that is sent from the Rasperry Pi I2C master. So in the case of the example Python code shown, it will blink 6 times each time the program is run.

You can expand this code in lots of ways to do more complex interaction, for example the Raspberry Pi can read bytes from the PiLeven with `bus.read_byte(I2C_ADDR)` and you can also read/write multiple bytes in a sequence.

## Other I2C Slaves

The PiLeven has the same I2C pins as an Arduino Uno, the labelled SDA/SCL pins in one corner of the board and also the A4 (for SDA)/A5 (for SCL) Analog Pins in the opposite corner.

You can connect other I2C slave devices to these pins. Some examples are the [Freetronics Relay8](http://www.freetronics.com/products/relay8-8-channel-relay-driver-shield) or the [IMU9](http://www.freetronics.com/products/9-dof-imu-accelerometer-gyroscope-magnetometer#.VEAtaJss_RY), but there are thousands of I2C devices out there.

Once an I2C device is connected you can access it either from the Raspberry Pi, where the Pi acts as I2C bus master, *or* from the PiLeven acting as I2C bus master.

Unfortunately you can't have two bus masters at once or things get confused, either the Arduino or the Pi has to be configured as bus master at any time.

Remember that if you connect any I2C slave devices and communicate with them directly from the Pi, the communications is still at 5V level (via the PiLeven), not 3.3V.

## Disconnecting I2C

If you'd rather not have the I2C connected from the Raspberry Pi at all, it is possible to disconnect it. This also frees up the A4 and A5 pins on the PiLeven for use as analog inputs (when connected to the Pi these pins have pullups to 5V).

To disconnect I2C, use a knife or scalpel to carefully cut the two solder jumpers marked "SDA" and "SCL" on the PiLeven board:

![Cut trace jumpers on PiLeven](images/cut_track_jumpers.png)

You can still use the I2C pins from the PiLeven if you like, exactly the same as on any Arduino compatible board. There just won't be any access from the Raspberry Pi side, any more.
