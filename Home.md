# DESCRIPTION

This repository contains the code for the d-fens PowerShell logging module. The logging module currently basically encapsulates the loig4net framework by defining helper functions.
It provides syslog style wrapper functions in the form of "Log-Debug", "Log-Info", "Log-Error" etc. You pass a string that contains the callee to the log function and a log message in the form:

	Log-Debug "funcenstein" "This is a message"

Inside the log4net configuration file the formatting options are then applied.

All Cmdlets are now digitally signed.

## LOG4NET

The module essentially encapsulates [Apache log4net](http://logging.apache.org/log4net). That means the main configuration on *how" to log is done in the [log4net configuration file](../blob/master/Log4netConfiguration.xml). Base options like destination path etc are configured in the [module configuration file](../blob/master/biz.dfch.PS.System.Logging.xml).

So if you want to have the module log to the console you would configure something like this:

	<appender name="ConsoleAppender" type="log4net.Appender.ConsoleAppender" > 
		<layout type="log4net.Layout.PatternLayout"> 
			<conversionPattern value="%date{yyyy-MM-dd HH:mm:ss.fffzzz}|%message%newline" /> 
		</layout> 
	</appender> 
	<root> 
		<level value="ALL" /> 
		<appender-ref ref="ConsoleAppender" /> 
	</root> 

Check the end of the of the [log4net configuration file](../blob/master/Log4netConfiguration.xml#L75-79). You can also change the name of that file in the [module configuration file](../blob/master/biz.dfch.PS.System.Logging.xml#L197-L198).

# WINDOWS FILE PROTECTION

This is not specific to this module, but as this is probably the first module loaded you are very likely experiencing the error while loading this module.

By default, when you download the whole repo as a ZIP file, Windows might put a "Block" on the ZIP file (and all other files you extract from this archive). This eventually will stop you from loading the module with a message similar to this:

	$error[0].Exception.InnerException
	An attempt was made to load an assembly from a network location which would have caused the assembly to be sandboxed
	in previous versions of the .NET Framework. This release of the .NET Framework does not enable CAS policy by default,
	so this load may be dangerous. If this load is not intended to sandbox the assembly, please enable the
	loadFromRemoteSources switch. See http://go.microsoft.com/fwlink/?LinkId=155569 for more information.

You can then either use the Windows Explorer properties context menu to unblock the file or use the [Unblock-File](http://go.microsoft.com/fwlink/?LinkID=217450) Cmdlet to do that. Keep in mind that you either have to unblock the ZIP file before unpacking or unblock all files AFTER extracting.

# ALIASES

[[Log-Dbg|Out-MessageDebug]] Alias for messages with level nnn

[[Log-Debug|Out-MessageDebug]] Alias for messages with level DEBUG

[[Log-Info|Out-MessageInformational]] Alias for messages with level INFORMATIONAL

[[Log-Informational|Out-MessageInformational]] Alias for messages with level INFORMATIONAL

[[Log-Notice|Out-MessageNotice]] Alias for messages with level NOTICE

[[Log-Warn|Out-MessageWarning]] Alias for messages with level WARNING

[[Log-Warning|Out-MessageWarning]] Alias for messages with level WARNING

[[Log-Err|Out-MessageError]] Alias for messages with level ERROR

[[Log-Error|Out-MessageError]] Alias for messages with level ERROR

[[Log-Critical|Out-MessageCritical]] Alias for messages with level CRITICAL

[[Log-Alert|Out-MessageAlert]] Alias for messages with level ALERT

[[Log-Emergency|Out-MessageEmergency]] Alias for messages with level EMERGENCY

# FUNCTIONS

[[Out-Message]] Main logging Cmdlet

[[Out-MessageDebug]] Forwarder to Out-Message with level DEBUG

[[Out-MessageInformational]] Forwarder to Out-Message with level INFO

[[Out-MessageNotice]] Forwarder to Out-Message with level NOTICE

[[Out-MessageWarning]] Forwarder to Out-Message with level WARNING

[[Out-MessageError]] Forwarder to Out-Message with level ERROR

[[Out-MessageCritical]] Forwarder to Out-Message with level CRITICAL

[[Out-MessageAlert]] Forwarder to Out-Message with level ALERT

[[Out-MessageEmergency]] Forwarder to Out-Message with level EMERGENCY

# NOTE

Note: there is an older version of the logging framework that only supports text logging and event logging where all logging functionality is implemented via .NET classes in PowerShell. It is considerably slower and does not support plugins. However it runs without any third-party dependencies. If you are interested have a look at it in the _archive folder.