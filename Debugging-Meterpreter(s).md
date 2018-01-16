## Windows C Meterpreter
`#define DEBUGTRACE 1`

Add that to whatever file you would like to debug, then use `dprintf([format string])`
For more information, see the code responsible for it in [common.h](https://github.com/rapid7/metasploit-payloads/blob/master/c/meterpreter/source/common/common.h) by searching for the DEBUGTRACE macro.

Once that is in place, run [debugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview) as admin on the machine running the payload.  Be sure to select "Global_Win32" messages in the "Capture" dropdown box.

## Python Meterpreter
When setting up the handler for the connection in msfconsole:
`set PythonMeterpreterDebug True` 