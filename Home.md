Welcome to the CalVerifier wiki!

CalVerifier is written to use EWS to connect to mailboxes and get to the Calendar folder in those mailboxes.  
You can use the tool to connect directly to your mailbox (default), or you can create a text file with a list of SMTP addresses that the tool will connect to and check (command line switch -L). It can do this using Exchange Impersonation. To see how to set this up please check out the following:

How to: Configure impersonation:  
https://msdn.microsoft.com/en-us/library/office/dn722376(v=exchg.150).aspx

After connecting to the Calendar it checks each item in the calendar for known problems and reports those problem items in a log file located in the same directory as the executable file.

`Usage:`  
`CalVerifier [-L <filename>] [-M] [-V] [-?]`  
  
`-L   [List mode. Requires a file with SMTP addresses of mailboxes to check - one SMTP address per line.]`  
`-M   [Move mode. Will move problem items out of the Calendar to a folder called CalVerifier in the Mailbox.]`  
`-V   [Verbose. Will output tracing information.]`  
`-?   [Shows this usage information.]`  

`Privacy Note:`  
`The data files produced by CalVerifier can contain PII such as e-mail addresses.`  
`Please remove these files from your system after analysis and/or supplying them to support for analysis.`  
`For more information on Microsoft's privacy standards and practices, please go to https://www.microsoft.com/en-us/trustcenter/Privacy`

