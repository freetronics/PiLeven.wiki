*(This is a guide to using the [Freetronics PiLeven](http://freetronics.com/PiLeven) for serial communications with the Raspberry Pi.)* 

This page explains how serial communications is handled between the PiLeven and the Raspberry Pi, and how to customise the serial communications if desired.

# Serial Configuration

With a normal Arduino compatible board like the [Freetronics Eleven](http://freetronics.com), there is a USB to Serial chip that talks serial to the ATMega328p microcontroller on the board, and USB to your computer. Depending on your computer's OS, the USB serial port may as a COM port, or with a name like `/dev/ttyACM0` or `/dev/tty.usbserial-DABDrIF`.

![PiLeven Block Diagram](images/PiLeven%20Block%20Diagram.png)

With PiLeven, the Serial link doesn't go via USB - it goes from the PiLeven's microcontroller to the Raspberry Pi's internal serial port. As these serial ports use different voltages, there is 5V to 3.3V level translation in between them.

The Raspberry Pi serial port has the name `/dev/ttyAMA0`. As the Arduino IDE doesn't currently recognise `/dev/ttyAMA0` as a valid serial port, the [PiLeven installation script](http://freetronics.com/pages/pileven-getting-started-guide) places a text configuration file in `/etc/udev/rules.d/`. This file creates a second name for the serial port, `/dev/ttyS99`. Either name refers to the same serial port, the one connected to the PiLeven.

This serial port is how sketches are uploaded to the PiLeven in the default configuration.

# The External Serial Connection

At one end of the PiLeven is a set of pads which form an external 5V TTL serial port:

![PiLeven Serial Pins](images/serialpins.png)

These pins are arranged with a common pinout called the "FTDI cable pinout", which means lots of serial cables can plug right in. For example our own [Freetronics USB Serial adapter](http://freetronics.com/usbserial) is compatible. Here's a picture of that adapter mounted directly to pins soldered onto the PiLeven:

![PiLeven with USBSerial](images/pileven_usbserial.png)

These pin connections allow you to communicate directly with the ATMega328p on the PiLeven. For example, you can use these pins to program the PiLeven from another computer. To do this, run Arduino IDE as normal on the other computer and select the USB/Serial converter as the serial port for the board.

You can also use these pin connections to communicate directly with the Raspberry Pi instead of the PiLeven. To do this, swap the TX and RX connections from the adapter. (If you're confused about which way TX and RX normally send data, refer to the arrows on the block diagram above.)

The external serial port can be used even when the PiLeven is not attached to a Raspberry Pi.

## External Serial Power

The "VOUT" pin on the serial port allows a serial adapter to provide 5V to the PiLeven. If a Raspberry Pi is attached then this will also attempt to power the Pi.

You may not want this, for example if the Raspberry Pi is already powered or if the serial adapter doesn't have enough current capacity to power the Raspberry Pi plus any peripherals.

To disconnect the "VOUT" pin permanently, use a knife or a scalpel to carefully cut the cut-track jumper next to the "VOUT" label on the board.

# Advanced Serial Port Configuration

The sections below describe the ways that you can reconfigure the serial port if you need custom behaviour.

# Linux Serial Console

When you set it up from nw, the Raspberry Pi's internal serial port is used as a serial console by Linux. If you connect a serial cable to the Raspberry Pi then you would see Linux kernel messages printed there as it boots, and then you can use it as a text-based terminal (tty) to log in.

In order to avoid interfering with any Arduino sketches, this functionality is disabled by the installer script when you set up the PiLeven.

## Re-Enabling Kernel Messages

The installer disables Linux kernel console messages by removing the text `console=ttyAMA0,115200` from the command line found in the file `/boot/cmdline.txt`. This file contains the Linux kernel boot arguments. If the argument `console=ttyAMA0,115200` is present then the console boot arguments will be sent to the serial port, and can be received by the PiLeven.

The installer saves the original version of this file, with the console argument intact, in the file `/boot/cmdline.txt.prepilv`.

## Re-Enabling Terminal (tty) Login

The installer disables serial console logins in one of two ways, depending on your Raspberry Pi distribution.

**For distros that use `init`**, such as Raspbian, it comments out a line at the end of /etc/inittab:

    T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100

By placing a `#` character in front of this line, the terminal is disabled:

    #T0:23:respawn:/sbin/getty -L ttyAMA0 115200 vt100

You can re-enable the console by uncommenting it (removing the `#`) and then running `sudo kill -HUP 1` - a command which sends `init` a "hang up" signal and causes it to re-read the `inittab` file.

**For distros that use `systemd`**, such as Arch or Pidora, the serial port console login is automatically disabled when the console argument is removed from the Linux kernel arguments in `/boot/cmdline.txt` (see above).

# Automatic Reset

The PiLeven makes use of an automatic reset function, triggered by the `RTS` line of the serial port, to automatically reset whenever the PiLeven serial port is opened. This is the same as normal Arduino compatible boards, and allows the bootloader to automatically start up when you press "Upload" in the IDE.

With the automatic reset disabled, you need to press the "Reset" button to reset the board each time you go to upload a new sketch.

## Disabling automatic reset from Raspberry Pi Serial

The Raspberry Pi enables automatic reset via a program which configures GPIO 17 on the Pi as the `RTS` for the serial port. To temporarily disable this function, you can run the program `set_pin_alt.py` (the installer copies this program to `/usr/local/bin/set_pin_alt.py`)

    sudo set_pin_alt.py 17 INPUT

This configures GPIO 17 for the input function, instead of the RTS function. This disables the auto-reset.

To re-enable the auto-reset, set GPIO 17 to function "ALT3" (on GPIO pin 17, ALT3 is serial RTS):

    sudo set_pin_alt.py 17 ALT3

To learn more about the alternate functions of Raspberry Pi GPIO pins, see [this section of the eLinux wiki](http://elinux.org/Rpi_Low-level_peripherals#General_Purpose_Input.2FOutput_.28GPIO.29).

The `set_pin_alt.py` tool can be used to configure other pins as well, run `set_pin_alt.py --help` to find out more.

### Permanently Disabling

To disable automatic reset after a reboot, you need to edit the udev rules file `/etc/udev/rules.d/99-PiLeven-ttyAMA0-config.rules`. Normally the rule in this file reads:

    KERNEL=="ttyAMA0", ACTION=="add", SYMLINK+="ttyS99", RUN+="/usr/local/sbin/set_pin_alt.py 17 ALT3"

To disable automatic reset permanently, remove the RUN+= section from the end. The edited line will read like this:

    KERNEL=="ttyAMA0", ACTION=="add", SYMLINK+="ttyS99"

Don't delete the file entirely, unless you aren't using the Arduino IDE and don't need the `/dev/ttyS99` link.

If software disabling isn't certain enough, you can also disable the autoreset function in hardware (see below)!

## Disabling automatic reset from External Serial

The external serial pins will automatically reset the PiLeven via the "CTS" pin, marked on the PiLeven board.

![PiLeven Serial Pins](images/serialpins.png)

To disable automatic reset when using external serial, use a knife or scalpel to carefully cut the cut-track jumper next to the CTS label.

# Disconnecting Serial

If you don't want the serial port connected between the Raspberry Pi and the PiLeven at all, you can disconnect it entirely by carefully cutting between the two solder jumpers marked TX and RX, using a knife or scalpel:

![Cut trace jumpers on PiLeven](images/cut_track_jumpers.png)

You can also cut the "RST" jumper, to disable auto-reset in a permanent fashion (although we usually recommend disabling in software, as described above).

