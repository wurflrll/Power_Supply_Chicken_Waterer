# Chicken Waterer Power Supply

24V power supply to power drain valve, water input valve, apple cider vinegar,
servo motor, and the base microcontroller of my chicken waterer


The first revision of the board failed on startup when the Servo was connected, in-rush current to the motor fried the on-board buck regulator.  After turning off the power supply, it became obvious the buck no longer worked, it's output was stuck in a high impedance state.  At the same time the board failed, the Arduino was fried.  This is likely due to some ringing on the 5V line when the failure first happened (due to the inductor and capacitor).