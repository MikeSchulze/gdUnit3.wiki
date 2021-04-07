# GdUnit3 Command Line Tool
Gdunit3 provides a tool that allows you to run a specific set of test suites and tests offline from the command line.
The tool is called 'GdUnit3CmdTool' and is located in the plugin folder of gdUnit3 and provides a set of commands.
To get an overview of the available commands, execute it with the command `-help`.


```
----------------------------------------------------------------------------------------------
 GdUnit3 Comandline Tool

 Usage:
        runtest -a <directory|path of testsiute>
        runtest -a <directory> -i <path of testsuite|testsuite_name|testsuite_name:test_name>

-- Options ---------------------------------------------------------------------------------------

  [-help]                                 Shows this help message.

  [--help-advanced]                       Shows advanced options.

  [-a, --add]                             Adds the given test suite or directory to the execution pipeline.
     -a <directory|path of testsuite>

  [-i, --ignore]                          Adds the given test suite or test case to the ignore list.
     -i <testsuite_name|testsuite_name:test-name>

  [-c, --continue]                        By default GdUnit will abort on first test failure to be fail fast, instead of stop after first failure you can use this option to run the complete test set.

  [-wr, --write-report]                   Writes an HTML report to the specified directory. If no directory is specified, the project root directory is used as the default location.
     -wr [report directory]

````

## Preconditions to run on Windows 10
- setup test environment as follow

  Add the environment variable `GODOT_BIN` by open a termial and enter the command.
  Replace the path 'D:\develop\Godot.exe' with your own location where you have Godot installed.
```
setx GODOT_BIN D:\develop\Godot.exe
```
Now you can run your tests by `runtest [cmd]`


## Preconditions to run on MacOS
- setup test environment as follow
  
  Set an alias 'godot' to godot installation path.
```
 alias godot='//Applications/Godot.app/Contents/MacOS/Godot'
``` 
 Set an alias to enable run the GdUnitTool by a single command.
```
 alias=runtest='godot --path $PWD -d -s ./addons/gdUnit3/GdUnitCmdTool.gd'
```

Now you can run your tests by `runtest [cmd]`
