# Ops 102 Reading Notes 3

### What is the BIOS?

Basic Input Output System is a utility program that loads the operating system when a system is first turned on.

*Use analogies from your previous background to explain what happens during the booting process?*

CPU starts the boot process by starting the BIOS program. The BIOS will grab the date, time and other user settings from another chip on the motherboard, the CMOS. It will check the power supply, RAM, External devices to make sure everything is working correctly before going into the boot sequence where it will load the initial drivers and place the Operating system into RAM for use. System control is then given to that Operating system after fully loading.

### What is the “Power On Self Test”?

POST is where a computer checks the internal computer systems components for compatibility and connection to ensure no errors are present before loading the operating system

### What is the CMOS?

CMOS or Complementary Metal Oxide as it relates to computers is used to store critical data needed in the start up sequence of a computer such as time, date and user settings. It is also known as a "Real Time Clock"

### What is the CMOS battery?

CMOS is considered "NVRAM" or Non-Volatile RAM as long as a powered battery is connected. The battery ensures that the settings in the CMOS are retained after powering down a computer to be used at the next boot sequence.