1. UARTIntHandler()
     1. Clears the asserted interrupts
     1. Get interrupt status
     1. Go to UARTGetNum()

1. UARTGetNum()
    1. UART0_BASE gives that char to charNum
    1. Compare: Is charNum the same as enter key in ASCII?
        - YES: Prints "Enter Key Pressed", set startGame to True and go to roundStart().
        - NO: Prints that char to Tera Term, add that ASCII value to nameNum, return to interrupt
![UART](https://user-images.githubusercontent.com/61212602/82767020-fb219400-9dd8-11ea-920c-2d2533b00688.png)

