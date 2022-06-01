### **THE TRANSFORMER ISNT WORKING ON MOMENT, I STILL PROGRAMING IT, (I WILL DELET THIS PART WHEN I FINISH) - THIAGO1255**

# What is:
### A block to control max energy to pass in the wire.

# How to use:
### Connect wire in the 2 points and aply a redstone signal proportional at max energy [use M to max energy and R to redstone signal: M=(R+1)*2048]

## How the code works:
### It block energy to pass from wire and make it (the energy) go to a buffer (energy storage system) that the i/o of energy is controled via the "M=(R+1)*2048"

## MATHMATIC NOTES: --------------------------------------  
HV max values: 32768 cable 4096 conector
                divided by 16:
                    redstone | max value
                            0: 2048
                            1: 4096
                            2: 6144
                            3: 8192
                            4: 10240
		            5: 12288
		            6: 14336
		            7: 16384
		            8: 18432
		            9: 20480
	                   10: 22528
		           11: 24576
                           12: 26624
		           13: 28672
		           14: 30720
		           15: 32768