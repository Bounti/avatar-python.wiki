## Welcome to the avatar-python wiki!

# Configuration script : 

### Avatar Python is configurable thought a Dictionary object where you must define the Analyzer, the Emulator and the Target.

`self.configuration = {`
    `"output_directory"          : self.outputDirectory,`
    `"configuration_directory"   : os.getcwd(),`
        `"analyzer"                  : {"name" : "analyzer",     "configuration": analyzer_configuration },`
        `"emulator"                  : {"name" : "emulator",    "configuration": emulator_configuration },`
        `"target"                    : {"name" : "target", "configuration": target_configuration },`
`}`

### The main class of Avatar-Python is System which expose all the available feature.
### The first argument is the configuration previously defined and some optional arguments such as Debug and Trace.

`avatar = System(conf.getConfiguration(), ["--debug", "--trace"])`

### Next you need to fill Analyzer/Emulator/Target 'configuration' fields : 



