Download the latest NRPE on the raspberry pi and configure with the instructions provided by Nagios. 

Open the Nagios UI, navigate to CCM, select commands and then add a command. For the command line: `$USER1$/check_nrpe -H $HOSTADDRESS$ -c command_name`. 

Next, add a service to the IP address where your pi is located. Use the command you just created with no arguments. I used 'xiwizard_nrpe_service' for the template. Apply configuration. 

You can also do all this from the command line of the Nagios server, but I have access to the UI so that made it easier.

