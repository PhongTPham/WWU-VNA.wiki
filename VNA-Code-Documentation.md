
Background

The code for my 2019 Vector Network Analyzer (VNA) design will be primarily piggy-backing off of the Energia code that was made by Dr. Frohne and JD. My only changes to the VNA hardware that would affect the code was that I chose to use the differential mode that the MSP432 offers. This meant that I would need to add libraries from the Texas Instrument and change the pins I want to use on my MSP432. I also have to comb through all the prior files to make sure I understand what's going on with the code.

Troubleshooting

Finding the TI libraries wasn't too difficult and I just had to change my ADC14singleDifferential2sCompliment.c into .cpp and .h files. Then I had to change the names of functions so that they wouldn't conflict with an existing ADC14VNA file.

I need to set the pins P5.4 and P5.5 for the reference channel and P5.1 and P5.2 for test channel to accommodate for the differential mode on my differential MSP432 design.

Improvements

My ADC files are separate and could work concurrently. But I could merge them together to have one single file instead so it's more clean and uniform as code.