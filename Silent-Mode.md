## Command Line Usage
Below is the usage information that is needed to run the tool via the command line in Silent Mode as part of a script. You can still run the tool directly by double-clicking on the executable if Silent Mode is not needed. Silent Mode is only supported in versions 1.1.0 or newer.

    Usage: C2-Validator_vX.X.X.XXXXX.exe [-s | -?]

    Options:
      -s, -S         Runs the validator in silent mode for scripting.
      -?, -h, -H     Displays this usage information.

## Return Codes
The following is a list of codes returned by the C2 Validator when ran via the command line in Silent Mode. The return codes can be used to control the execution logic/flow of a script implementing this tool.

|Code | Definition                                                                              |
|----:|:----------------------------------------------------------------------------------------|
|0    | Certificate checks PASSED, or in the case of using help, execution was successful.      |
|1    | Certificate checks FAILED.                                                              |
|10   | No certificate binding found on port 4242 or other related cryptographic errors.        |
|82   | Invalid command line option provided.                                                   |
|4316 | Certificate bound to port 4242 was not found in the 'Local Machine/Personal' store.     |

More info can be found [here](https://docs.microsoft.com/en-us/windows/win32/debug/system-error-codes) for reference.

## Scripting Example
Save the following script in a text file called `test.bat`, and run it next to the tool:

```bat
@echo off

C2-Validator_vX.X.X.XXXXX.exe -s

IF NOT %ERRORLEVEL% == 0 GOTO error
echo OK
GOTO end

:error
echo Check failed with error code %ERRORLEVEL%.
:end

pause
```

**Note:** The `pause` in the last line is just to keep the window open to see the results. Only error messages will be reported by C2 Validator apart from the return codes when ran in Silent Mode.