Welcome to the LiMEaide wiki!

Here we will try to provide more detailed information of how to use LiMEaide and what results expect.

## What is LiMEaide
LiMEaide is a python application that will simplify Linux digital forensics in a remote environment. In order to use LiMEaide all you need to do is feed a remote Linux client IP address, sit back, and consume your favorite caffeinated beverage.

## Well how does it work?
1. Make a remote connection with specified client over SHH
2. Transfer necessary build files to the remote machine
3. Build the memory scrapping Loadable Kernel Module (LKM) LiME
4. LKM will dump RAM
5. Transfer RAM dump and RAM maps back to host
6. Build a Volatility profile 