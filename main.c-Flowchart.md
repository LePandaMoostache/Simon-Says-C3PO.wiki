**main.c**
1. Set period to 10000000
2. Set the clock to 10MHz
3. Call PortFunctionInit()
4. Call UART_init()
5. Call GPIOF_Interrupt_Init()
6. Timer0A_Init(period)
7. Print statement to UART, uses Tera Term
     - Title of the Game
     - Instructions
     - Prompts user to type their name
8. While loop to allow interrupt handlers function until user gets a game over.
![main](https://user-images.githubusercontent.com/61212602/82764693-8bee7480-9dc5-11ea-9285-965788d9fad1.png)
