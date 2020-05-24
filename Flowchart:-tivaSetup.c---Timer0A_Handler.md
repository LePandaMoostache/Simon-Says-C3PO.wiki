1. Timer0A_Handler
     1. Clear (or acknowledge) trigger flag of TIMER0A
     1. UART prints how many seconds left to Tera Term
     1. Decrease variable timerSeconds by 1
     1. Is timerSeconds equal to 0?
          - YES: Go to roundCheck()
          - NO: Return to Timer0A interrupt

![timer0A](https://user-images.githubusercontent.com/61212602/82764835-c573af80-9dc6-11ea-90cd-ca8b2f8ca3fd.png)