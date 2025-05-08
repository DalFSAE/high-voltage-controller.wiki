## Device: High Voltage Controller

### What Worked?
**The High Voltage Controller precharge reliably, every time.** Unlike other systems on the car.
The testing process was fully documented on GitHub [here.](https://github.com/DalFSAE/high-voltage-controller/issues/5) The reliability of this circuit was important, otherwise we would have to open the accumulator to repair it like last year. 

CAN allowed us to display the BMS and IMD status directly on the dash. This helped in passing electrical tech, as the judges could see our vehicle correctly identified a fault, even though the TSAL was broken.

CAN logging meant we could view the high voltage status during our post race analysis.

All high voltage and contactor control logic code worked exactly as expected. 


### What to Improve?
The current sensor ADC outputs did not correctly to the CAN bus, this is likely due to the code being AI generated garbage added last minute. This code, and anything written within 2 weeks of FHE should be reviewed and rewritten. 

The TSSI logic would return the function false, before properly updating the state of the light. This meant that during electrical tech, when the judges went to induce a BMS or IMD fault, the car would correctly deenergize, but the light would stay green. This could be caught with full system testing before hand.

In some datasets the CAN data from the HVC would drop. This would also cause the BMS and IMD status lights to turn off. This was only observed after the car was on for many minutes. The reason for this is still unknown. 

A hardware jumper was added, so that the Orion BMS could directly control the ground of a SDC relay. This should have been caught during bench testing. 

The pinout of the HVC needs to be improved. Consider:
- adding more grounds, 
- spare power outputs. 
- moving SDC out to the PCM connector
- adding a pass through signal to the PCM and main IO connectors. i.e. a trace connecting J1.Pin1 to J2.Pin1

Jumper on the CAN bus was convenient for bench testing, but inaccessible while in the pack. Being able to modify resistors in the accumulator CAN networks would be useful for debugging trackside. 