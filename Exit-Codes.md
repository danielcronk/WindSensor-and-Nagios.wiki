Based on the warning and critical values set at the beginning of the script, I did a series of if, elif statements to set an exit code. The exit codes are as follows: 

0=OK, 1=WARNING, 2=CRITICAL, 3=UNKNOWN

Under the `except` statement I used the sys.exit() command directly so that if an error occured, it wouldn't continue to try and find an average and get a divide by 0 error. At the end I used the `sys.exit(exit_code)` to close the program with the correct code. This command is essential because it is how Nagios knows the status of the service.