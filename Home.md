Welcome to the biz.dfch.PS.System.Logging wiki!

This repository contains the code for the d-fens PowerShell logging module. The logging module currently basically encapsulates the loig4net framework by defining helper functions.
It provides syslog style wrapper functions in the form of "Log-Debug", "Log-Info", "Log-Error" etc. You pass a string that contains the callee to the log function and a log message in the form:
Log-Debug "funcenstein" "This is a message". Inside the log4net configuration file the formatting options are then applied.

In case you have questions please let me know.
Ronald

Note: there is an older version of the logging framework that only supports text logging and event logging where all logging functionality is implemented via .NET classes in PowerShell. It is considerably slower and does not support plugins. However it runs without any third-party dependencies. If you are interested have a look at it in the _archive folder.