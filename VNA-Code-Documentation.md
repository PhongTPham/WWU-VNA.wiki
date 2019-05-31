
## Background

The code for my 2019 Vector Network Analyzer (VNA) design will be primarily piggy-backing off of the Energia code that was made by Dr. Frohne and JD. My only changes to the VNA hardware that would affect the code was that I chose to use the differential mode that the MSP432 offers. This meant that I would need to add libraries from the Texas Instrument and change the pins I want to use on my MSP432. I also have to comb through all the prior files to make sure I understand what's going on with the code. This took a lot of time since there's a lot of third party libraries and customer made libraries along with functions that weren't super well commented with some files that were well commented.

## Troubleshooting

Finding the TI libraries wasn't too difficult and I just had to change my ADC14singleDifferential2sCompliment.c into .cpp and .h files. Then I had to change the names of functions so that they wouldn't conflict with an existing ADC14VNA file. I did this to test out that functions for the differential mode ran with existing code. After this I took functions and variables in the differential files and moved them to the ADC14VNA.cpp file and .h file where appropriate. 

I also set up the MSP432 pins P5.4 and P5.5 for (A0 and A1) the reference channel and P5.1 and P5.2 (A3 and A4) for test channel to accommodate for the differential mode on my differential MSP432 design.

## Improvements

My pins 5.1 and 5.1 (A3 and A4) while "adjacent" are not sequential in numbering. I'm not sure if there's a conflict yet but asked on the TI website to remedy this issue. But a design improvement in the future is to just use adjacent and sequential pins so there that isn't any question in the matter anyway.