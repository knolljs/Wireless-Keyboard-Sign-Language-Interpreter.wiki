# Known Issues

We had an inconsistency with connecting the two HC-05 chips together. In the end we attributed this to a poor breadboard connections. The HC-05 chips are fairly straight forward in design so I would recommend to double check circuitry as well as resistors and even the breadboard if you have trouble getting it to power on the light.

Another problem is the slight inconsistency of the flex sensors after some use. The sensors needed constant adjustment with new straight and bent resistor values as well as needing to be soldered to create a constant connection.

# Takeaways

After completion of the project we realize that simple five flex sensors will not be accurate enough to detect sign language. Since both C and E in ASL look like 5 fingers bent we could not replicate the entire alphabet. A gyroscope or some form of motion detection would also be necessary for detecting letters such as J and Z which involve a motion as well as bending fingers. However the original idea of creating a way to type with your hand in a glove was successful. Further work would need to be one to integrate with an OS of a PC but the core idea of typing in one hand and having appear on the I-Board-Bot was successful.