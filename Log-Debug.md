
NAME

    Out-MessageDebug
    
SYNOPSIS

    Logs a DEBUG message to the default logger.
    
SYNTAX

    Out-MessageDebug [-FunctionName] <String> [-Message] <String> [[-Facility] <Int32>] [<CommonParameters>]
    
    
DESCRIPTION

    

PARAMETERS

    -FunctionName <String>
        
        Required?                    true
        Position?                    1
        Default value                $(throw("You must specify a function name for logging."))
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Message <String>
        
        Required?                    true
        Position?                    2
        Default value                $(throw("You must specify a message string for logging."))
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    -Facility <Int32>
        
        Required?                    false
        Position?                    3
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

    
EXAMPLE1

    
    C:\PS>Log-Debug "funcenstein" ("DateTime now '{0}'" -f [DateTime]::Now)
    
    
    Logs a DEBUG message for function "funcenstein" to the default logger, if enabled for this log level.
    
    
    
    
    
    
RELATED LINKS





