Welcome to the CalVerifier wiki!
This tool is still under construction - but will be finished soon so please check back.

CalVerifier is written to use EWS to connect to mailboxes and get to the Calendar folder in those mailboxes.  
You can use the tool to connect directly to your mailbox, or you can create a text file with a list of SMTP addresses that the tool will connect to and check. It can do this using Exchange Impersonation. To see how to set this up please check out the following:

How to: Configure impersonation:  
https://msdn.microsoft.com/en-us/library/office/dn722376(v=exchg.150).aspx

`Usage:`  
`CalVerifier [-L <filename>] [-M] [-V] [-?]`  
  
`-L   [List mode. Requires a file with SMTP addresses of mailboxes to check - one SMTP address per line.]`  
`-M   [Move mode. Will move problem items out of the Calendar to a folder called CalVerifier in the Mailbox.]`  
`-V   [Verbose. Will output tracing information.]`  
`-?   [Shows this usage information.]`  

If you run the utility with no switches, you can enter your credentials and it will run against your Calendar.