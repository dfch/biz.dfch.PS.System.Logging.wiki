	
NAME
	
    Out-Message	
    	
SYNOPSIS
	
    Logs a message to default message log file.	
    	
SYNTAX
	
    Out-Message [-Severity] <Int32> [-FunctionName] <String> [-Message] <String> [[-Facility] <Int32>] [<CommonParameters>]	
    	
    	
DESCRIPTION
	
    Logs a message in SYSLOG format to a predefined autoselected log file in a synchronous way.	
    	
	
PARAMETERS
	
    -Severity <Int32>	
        	
        Required?                    true	
        Position?                    1	
        Default value                $(throw("You must specify a severity level."))	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -FunctionName <String>	
        	
        Required?                    true	
        Position?                    2	
        Default value                $(throw("You must specify a function name for logging."))	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Message <String>	
        	
        Required?                    true	
        Position?                    3	
        Default value                $(throw("You must specify a message string for logging."))	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    -Facility <Int32>	
        A SYSLOG facility. Default $biz_dfch_PS_System_Logging.Facility.LOCAL0 (16).	
        	
        Required?                    false	
        Position?                    4	
        Default value                0	
        Accept pipeline input?       false	
        Accept wildcard characters?  false	
        	
    <CommonParameters>	
        This cmdlet supports the common parameters: Verbose, Debug,	
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,	
        OutBuffer and OutVariable. For more information, see 	
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 	
    	
INPUTS
	
    	
OUTPUTS
	
    This Cmdlet does not return a parameter.	
        	
    	
    	
    	
NOTES
	
    	
    	
        Reimplements the logging functionality from VCO.	
    	
EXAMPLE1
	
    	
    C:\PS>Logs a message to with facility := LOCAL0 and severity := Info	
    	
    	
    Out-Message $biz_dfch_PS_System_Logging.Facility.LOCAL0 $biz_dfch_PS_System_Logging.Severity.INFO "function-name" "Message string"	
    	
    	
    	
    	
    	
EXAMPLE2
	
    	
    C:\PS>Logs a message to with facility := LOCAL0 and severity := Info	
    	
    	
    Out-Message 16 6 "function-name" "Message string"	
    	
    	
    	
    	
    	
EXAMPLE3
	
    	
    C:\PS>Logs a message to with facility := LOCAL0 and severity := Informational. Full parameter names are specified.	
    	
    	
    Out-Message -Facility 16 -Severity 6 -FunctionName "function-name" -Message "Message string"	
    	
    	
    	
    	
    	
    	
RELATED LINKS
	
    http://dfch.biz/biz/dfch/PS/System/Logging/Out-Message/	
	
	
	
	
