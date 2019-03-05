The code defines both the wind and temperature analog pins from the sensor but I only use the wind pin. I used a baud rate of 9600 for the serial monitor. This same rate has to be set in the python code. 
The following formula is used to take the raw data and convert it to a usable wind speed value in MPH. `float windMPH = pow((((float)windADunits - 264.0) / 85.6814), 3.36814);`

I took this value and printed it to the serial monitor with a newline. There is a delay of 1 second between each loop. 