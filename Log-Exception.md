
NAME

    Out-MessageException
    
SYNOPSIS

    Writes an error record to a log target.
    
SYNTAX

    Out-MessageException [-ErrorRecord] <ErrorRecord> [<CommonParameters>]
    
    
DESCRIPTION

    Writes an error record to a log target.
    
    This Cmdlet writes a complete ErrorRecord to a log target including the actual ErrorRecord, the exception and a stack trace. If the exception contains inner exceptions they will be written to 
    the log target as well. Normally this Cmdlet will not be called directly but only inside a `trap` or `catch` block.
    
    The Cmdlet sets `$fReturn` to `$true` and returns `$null` if the exception message of the ErrorRecord equals `$gotoSuccess`. No message is logged in this case. Otherwise the Cmdlet sets 
    `$fReturn` to `$false`, sets `$OutputParameter` to `$null` and returns `$null`. If the exception message of the ErrorRecord equals `$gotoError` a terminating error is also generated.
    

PARAMETERS

    -ErrorRecord <ErrorRecord>
        
        Required?                    true
        Position?                    1
        Default value                
        Accept pipeline input?       false
        Accept wildcard characters?  false
        
    <CommonParameters>
        This cmdlet supports the common parameters: Verbose, Debug,
        ErrorAction, ErrorVariable, WarningAction, WarningVariable,
        OutBuffer and OutVariable. For more information, see 
        about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216). 
    
INPUTS

    
OUTPUTS

    This Cmdlet does not return a value.
        
    
    
    
NOTES

    
    
        See module manifest for dependencies and further requirements.
    
EXAMPLE1

    
    C:\PS>This example calls a method with a try/catch block. Upon exception a custom error record is created and written to the log via `Out-MessageException`.
    
    
    function Funcy($InputObject)
    {

        # main function code goes here ...
        
        try
        {

            $result = Some-ArbitraryHelperCmdlet;
        }

        catch
        {

            $er = New-CustomErrorRecord -msg "arbitrary-message" -cat NotSpecified -o "arbitrary-object";
            Out-MessageException $er;
        }

        
        # some more processing ...
    }

    
    
    
    
    
    
RELATED LINKS

    Online Version: http://dfch.biz/biz/dfch/PS/System/Logging/Out-MessageException/ 




