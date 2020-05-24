# Random Number Generator
<img src="https://thumbs.gfycat.com/WellgroomedConcreteHerring-small.gif" width="150" height="100" />

We want to make the LED order run different per person. We achieved this by using the following
* Use the ASCII value from keyboard input. Add that ASCII decimal value to an integer variable. The program finishes the total sum once the user presses the enter key. 
# Countdown Timer
<img src="https://user-images.githubusercontent.com/61212602/82767512-142c4400-9ddd-11ea-8e24-9e900a1fef46.gif" width="100" height="100" />

The countdown timer will ensure the user cannot leave the game idle. This makes the user have to decide quickly on what is the order of LEDs before the timer reaches zero.

# Continuous Growth
<img src="https://user-images.githubusercontent.com/61212602/82767678-2b1f6600-9dde-11ea-81dc-980390bc6bc6.png" width="100" height="100" />

In C, we are limited in using an array which cannot grow dynamically. We achieved this with a workaround that we make a defined size of both computer’s and user’s array then each new round we move the position of the computer’s array by the number of current rounds. 