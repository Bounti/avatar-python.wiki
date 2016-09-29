## Welcome to the avatar-python wiki!

# Configuration script : 


Avatar Python is configurable through a Dictionary object where you must define the Analyzer, the Emulator and the Target.

`self.configuration = {`
    `"output_directory"          : self.outputDirectory,`
    `"configuration_directory"   : os.getcwd(),`
        `"analyzer"                  : {"name" : "analyzer",     "configuration": analyzer_configuration },`
        `"emulator"                  : {"name" : "emulator",    "configuration": emulator_configuration },`
        `"target"                    : {"name" : "target", "configuration": target_configuration },`
`}`



The main class of Avatar-Python is System which expose all the available feature.
The first argument is the configuration previously defined and some optional arguments such as Debug and Trace.

`avatar = System(conf.getConfiguration(), ["--debug", "--trace"])`


Next you need to fill Analyzer/Emulator/Target 'configuration' fields : 


### The Target

The target represents the way you will communicate with the device under test.
Supported targets are listed below :

* Openocd Telnet : Through a TCP socket, Openocd is listening Telnet commands. This mode is pretty slow...

* Openocd Gdb : Avatar-python implements the GDB-MI protocol to communicate with OpenOcd GDB-Server.

* GDB : The GDB-MI client directly communicates with the GDB stub on the device under test. You need to load the stub before (see How To Load The GDB Stub section).

* SuperspeedJtag library : Avatar-Python uses the SuperspeedJtag library to communicate directly with device through a JTAG interface. Check SuperspeedJtag documentation to see supported chip.

