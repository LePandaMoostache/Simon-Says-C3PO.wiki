_Disclaimer: This was our method to see our timer, there are be better methods out there. We achieved this through debugging and reviewing the [user guide of Saleae Analyzer](https://support.saleae.com/protocol-analyzers/analyzer-user-guides/using-async-serial)._

# Steps
1. Connect the Logic Analzyer to the Tiva Board like below:
![logic](https://user-images.githubusercontent.com/61212602/82771077-b2c1a080-9def-11ea-9bd9-00aea5ceaf20.png)

1. Open [Saleae Logic](https://www.saleae.com/downloads/)

1. Look at "Analzyers".

![image](https://user-images.githubusercontent.com/61212602/82771145-de448b00-9def-11ea-9ef5-50a6dd299e29.png)

1. Set serial to Channel 0, then bit rate at 115200 (Same from Tera Term serial port setup).
![image](https://user-images.githubusercontent.com/61212602/82771158-e8ff2000-9def-11ea-8619-d56d5435b14b.png)

1. Press RESET on board and Start Simulation on software.

1. After getting a few seconds from Timer0A, look at the "Decoded Protocol"

![image](https://user-images.githubusercontent.com/61212602/82771306-6e82d000-9df0-11ea-9bef-db10c0175e07.png)

1. Use "Annotation" -> "Timing Marker Pair", then start the marker at "\r\r\n26" (26 seconds for this example) and end the marker at the first "\r" at "\r\r\n25".

1. Result: Get 1 second, in our program get an extra 73.5 microseconds delay. 

![image](https://user-images.githubusercontent.com/61212602/82771418-c91c2c00-9df0-11ea-984f-e6a503a53d9c.png)
