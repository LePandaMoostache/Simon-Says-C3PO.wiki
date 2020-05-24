1. GPIOPortF_Handler()
     1. Use switch debounces
     1. Is startGame true AND lostRound is false?
          - YES 
               - Action on SW1?
                    - YES
                         - Updates userCount by 1
                         - userCount is within 3, so 00 -> 01 -> 10 -> 11 -> 00 -> etc
                         - Prints "Color currectly selected: "
                         - Goes to userLEDSwitchCases with userCount number
               - Action on SW2?
                    - YES
                         - Prints "Confirm Press"
                         - Adds userCount to userArray's current position
                         - Displays user's confirmed LED number
                         - Updates position by 1
                         - Is position equal to currentRound + 1? 
                              - YES
                                   - Go to roundCheck()
                              - NO
                                   - Return to interrupt

![gpioF first](https://user-images.githubusercontent.com/61212602/82764863-07045a80-9dc7-11ea-9af5-3899f6e4824e.png)

![gpiof second](https://user-images.githubusercontent.com/61212602/82764883-24d1bf80-9dc7-11ea-9a8c-ec8c6fd8317b.png)
