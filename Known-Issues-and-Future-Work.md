# Known Issues
## Issue #1: Quick comparison then goes to next round
This can be easily fixed by adding a SysCtlDelay(delay), where integer delay can be 10MHz to give a second or 20MHz for 2 seconds. 

## Issue #2: First second is 0.5 seconds, not 1 seconds
![Logic_lqfJIAMw2b](https://user-images.githubusercontent.com/61212602/82770845-e3550a80-9dee-11ea-9a57-3291708b9298.png)

We noticed the timer holds the first second for half a second, quicker than intended. The second second is roughly more than a second, with an extra delay of 73.5 microseconds. This can be the cause of that buffer while UART is either done receiving or transmitting the data.

# Future Work
-	We can use a LCD Display to display the timer separately from the Tera Term. Using only Tera Term software cluttered the screen with timer and various print statements. 
-	The next item can be an external breadboard, where we can have around 3 switches to choose and confirm each LED color. We can also use external LEDs instead of PF1 to PF3 LEDS. 
-	Lastly, we can use a buzzer or speaker to hear if we won or lost a round for audible feedback.


