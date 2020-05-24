**game.c**
1. roundStart()
     1. If bool startGame is true
          - Prints "ROUND %i", depends on currentRound, default is 1.
          - If as long not the first round: repeat the LED order
          - First round and new rounds: 
               - randomLED = (nameNum+rand()) % 3 + 1 (Uses our own random equation)
               - Add randomLED number to COM array
               - For demo purposes: Print color statement on TeraTerm 
     1. If bool start is false, if by any chance while running
          - Error case: Prints "NOTHING HAPPENS"
![roundStart](https://user-images.githubusercontent.com/61212602/82764748-01f2db80-9dc6-11ea-8e21-f2349f3ae00b.png)

1. roundCheck()
     1. For loop: Prints index number of COM array and user Array
     1. Is COM array same as user array?
          - YES: Increase correct count
          - NO: Decrease correct count
     1. Is correct count match with currentRound?
          - YES
               - Reset userCount
               - Reset position
               - Decrease timerSeconds by 1, that way next round is "faster"
               - Increase currentRound by 1, to indicate correct next round number
               - Jump to roundStart()
![roundCheck](https://user-images.githubusercontent.com/61212602/82764741-f30c2900-9dc5-11ea-9d07-4cf234cbf8c3.png)
