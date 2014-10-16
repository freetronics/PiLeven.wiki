*(This is a guide to using the [Freetronics PiLeven](http://freetronics.com/PiLeven) with the [Firmata](http://firmata.org/) open source library.*

Using PiLeven allows you to upload sketches directly from your Raspberry Pi. However sometimes you just want to control the pins of the PiLeven directly from host software on the Raspberry Pi.

[Firmata](http://firmata.org/) is a great library, built into the Arduino IDE, that allows you to do this. The Arduino runs a sketch called the "Firmata firmware", and then your Raspberry Pi can send Firmata commands to interact with it. Firmata has libraries for most common programming languages.

# Installing Firmata Firmware

In the Arduino IDE on your Pi, choose File -> Examples -> Firmata -> StandardFirmware.

When the StandardFirmware sketch opens, click Upload to upload it to your PiLeven.


# Testing Firmata Firmware

There's a helpful program called `firmata_test` that gives you a GUI where you can interact directly with Firmata on the PiLeven. Using `firmata_test` you can outputs, read inputs, etc.

[Download a pre-built copy of firmata_test for Raspberry Pi here](https://github.com/freetronics/firmata_test/releases/download/initial/firmata_test.zip). This version is built for Raspbian, but it should work with other Raspberry Pi distros as well. If it doesn't work then you can [download the source and compile it from scratch](https://github.com/freetronics/firmata_test).

After you execute `firmata_test`, a window will appear. Select `ttyS99` from the "Ports" menu. Then you'll see an instant readout of all the pins on the PiLeven board:

![firmata_test Running](images/firmata_test.png)

You will see the ADC values randomly changing as they pick up noise (unless something is connected). If you click the Pin 13 "Set" button then you can see the onboard red LED toggle on and off.
In the example above, we've set Pin 9 to "PWM" mode and used the slider to change the PWM value.

`firmata_test` is a good program to check Firmata is up and running. However you probably want to do something more intricate than just pointing and clicking.

# Using the pyFirmata Library

We're going to start by using the [pyFirmata module](https://github.com/tino/pyFirmata) for the [Python programming language](http://www.python.org/). pyFirmata can be installed with Python's `pip` package manager utility.

Start by installing `pip` itself. On Raspbian, the command to run is:

    sudo apt-get install python-pip

After the apt-get command completes, use `pip` to install pyFirmata:

    sudo pip install pyfirmata

(Note the package name on the command line is all lowercase letters.)

Once firmata is installed, you can open an interactive Python session to interact with the PiLeven. Run this command to launch the interactive Python terminal [IPython](http://ipython.org/):

    ipython

(If `ipython` isn't installed, you can just run `python` for a no-frills interactive Python session.)

Type the following commands into the Python interpreter to test the pileven by turning on and off the onboard LED:

    from pyfirmata import Arduino
    pileven = Arduino(99)
    pileven.digital[13].write(1)

At this point the LED should be on.

    pileven.digital[13].write(0)

At this point the LED should be off.

You can combine all of this into one executable Python file using a text editor:

    #!/usr/bin/env python
    from pyfirmata import Arduino
    import time
    pileven = Arduino(99)
    while True:
        pileven.digital[13].write(1)
        time.sleep(1)
        pileven.digital[13].write(0)
        time.sleep(1)

Then mark it executable and run it by running two commands in the terminal like this:

    chmod +x myprogram.py
    ./myprogram.py

Congratulations, you're blinking an LED with Firmata!

Check out the [pyFirmata README](https://github.com/tino/pyFirmata#usage) page for some more example code, including how to read from analog inputs.

Just remember that the serial port for the PiLeven is called `/dev/ttyS99`, and you can shorten this to `99`. So if the example says:

    board = Arduino('/dev/tty.usbserial-A6008rIF')

You can replace this with either

    board = Arduino('/dev/ttyS99')
or

    board = Arduino(99)

Have fun!

# Other Libraries

Not a Python fan? There are dozens of other Firmata libraries for different languages:

* [johnny-five framework for Node.js (JavaScript)](https://github.com/rwaldron/johnny-five)
* [Carica library for PHP](https://github.com/ThomasWeinert/carica-firmata)
* [arduino_firmata for Ruby](https://shokai.github.io/arduino_firmata/)
* [Funnel for Processing, Action Script 3, and Ruby](http://funnel.cc/Software/HomePage)

[Dozens more host libraries are linked from the Firmata home page](http://firmata.org/wiki/Download#Host_Software).




