The following is copied from "Power Monitoring For Flight-Critical COTS Avionics" by Jim Heaney, Chief Safety Officer, RIT Launch Initiative, February 2023.

# Executive Summary

To increase the RIT Launch Initiative’s confidence in the charge levels of batteries pre-launch, an issue that has plagued the team for years, several battery monitoring and management systems are being implemented in our avionics. One of these systems is a passive monitor of the voltage and current draw of the COTS deployment avionics, using the Texas Instruments INA219. This would be integrated into the rocket’s deployable payload, where higher-capacity batteries could not feasibly be implemented, so understanding charge level is critical. The team would use data relayed from the payload’s custom avionics to understand the state of the batteries, as well as to collect secondary data regarding the health and performance of these flight-critical systems. While the implementation of such monitoring does result in an electrical connection between COTS and SRAD systems, the team has taken steps to mitigate risk and has provided a number of safety checks, to ensure the operation reliability of the COTS systems is not impacted.

# Background

The RIT Launch Initiative has had a long and difficult history when it comes to batteries, specifically discharged batteries. Many tertiary flight systems and non-critical payloads/experiments have failed as a result of launching with batteries that were dead or near-dead. To mitigate this going forward, the RIT Launch Initiative has invested considerably in R&D towards the monitoring, supplementing, and upgrading of battery systems in all SRAD avionics. Many of the modern avionics developed by RIT integrate power management and battery charging circuitry, that allow us to ensure our batteries are at 100% charge the moment they are integrated into the rocket, and in many cases, we can continue to charge after integration and up until the moment the rocket is put onto the rail. While these systems are actively being field-tested and deployed on SRAD avionics, we are taking a much more passive, less intrusive approach when it comes to COTS systems.

# Monitoring Overview

For most COTS avionics, the solution to dead batteries is simple; just use a bigger battery. While this strategy works well for avionics in the rocket itself (this year’s IREC rocket has deployment avionics rated to standby for weeks on the pad), the same solution cannot be readily applied to space-constrained applications, like our deployable payloads. Even leveraging new-to-hobbyist battery chemistry technologies like high-voltage lithium (LiHV) and sacrificing secondary and tertiary mission objectives for the sake of more battery space, we are left with extremely short timeframes to integrate and launch the rocket. Concerns stemming from unknown, possibly low battery levels caused the RIT team to scrub launches 3 times last year at IREC. 
To mitigate this issue going forward, and to give the team a better understanding of the charge level of the batteries in the payload, battery monitoring has been integrated into the 2023 payload’s SRAD electronics. In addition to the aforementioned active recharging and monitoring for the system’s own batteries, the custom avionics (called SCRAP – the System for Controlling and Recording Airbrake Performance) includes two pass-throughs for the COTS flight computer’s batteries. These pass-throughs allow SCRAP to monitor the voltage level and instantaneous current consumption of the COTS systems, and relay that information back to the ground station over a 900MHz LoRa data link. In addition to providing a final go/no go before launch, this can be used to check on battery health at any point post-integration.

As a secondary benefit, monitoring the batteries for the COTS electronics allows us to verify multiple aspects of the operation of these systems. For instance, we can look for a spike in current to understand when the COTS electronics have attempted to deploy a charge. We can also verify the current consumption of the avionics under on-pad real-flight conditions and see if these conditions differ from our benchtop testing.  

If proven successful with SCRAP, future systems may integrate this technology for the GPS tracker and other batteries, allowing the ground support team to fully understand the entire vehicle’s health in real time, rather than relying on estimates and benchmarks from limited pre-launch testing.

# Monitoring Implementation

The current/voltage monitoring on SCRAP is implemented using an Application-Specific Standard Products (ASSP) from Texas Instruments. Texas Instruments offers almost 200 power monitoring ASSPs, and they are just one of a few dozen brands that offer similar products that all could have been used to accomplish this goal. Ultimately, the team standardized around using the INA219, a bidirectional current/voltage/power monitor IC with a standard i2C interface. This component was chosen for its availability (both as a bare IC and in the form of evaluation boards for our software team), reliability, and documented widespread use. Adafruit, amongst other hobbyist-focused businesses, sell products integrating the INA219, meaning that there was plenty of publicly available testimonials and examples of its usage. Beyond that, members of our team have used the INA219 and other ICs from the same family during their co-ops and internships, and could personally attest to their capabilities and reliability. I myself used them extensively on one of my co-ops, and have made more than a dozen systems integrating the INA219 or its siblings. 

One of the only downsides to the INA219 is that it can only monitor a system it is a part of, or at the very least shares a common ground with. While truly electrically isolated monitoring schemes were explored, they were found to be larger, more complex, more expensive, more prone to failure/interference, and usually resulted in extraneous power draw from the COTS system, the opposite of what we wanted. So as a result, there is a single electrical connection between the SRAD systems of SCRAP, and the COTS systems of the batteries. To prevent any potential failures of the SRAD system from influencing the COTS systems, a number of safeguards are implemented.

# Monitoring Impact & Safeties

In normal operating mode, the INA219 will have virtually no impact on the system it is monitoring. The two inputs of the chip’s programmable gain amplifier, Vin+ and Vin-, require only 20μA of bias current in active measurement mode, and that drops to a nominal 0.1μA leakage current in shutdown mode between measurements. Vin-, where the bus voltage is measured, has a nominal input impedance of 320kΩ. The only other component required for the INA219 to function is a shunt resistor, to measure current draw. A 100mΩ shunt, capable of continuous 1.5A operation (although derated to 1A as a factor of safety and also considering the elevated ambient temperatures) was specified. The expected continuous power draw of the COTS electronics is under 50mA, which’d result in a <0.005 volt drop. Even transients, such as those expected when e-matches are firing, would only momentarily result in a voltage sag of less than 0.1 volts. Considering the COTS electronics we are employing are internally regulated with linear dropout regulators, this slight increase in resistance will, if anything, make them run slightly cooler, and at worst do absolutely nothing to them. The use of LiHV batteries in this application more than outweighs any losses from the shunt resistor and ensures the input voltage to the COTS electronics is still within acceptable levels until the battery is critically depleted. These LiHV batteries are also well below the rated voltage range of the INA219, which is 26 volts.
A number of safeguards are implemented on the monitoring system, both internal to the INA219 and in regard to its integration with SCRAP, to ensure an abnormality in the SRAD system does not impact the COTS systems. 

One of the most important features of the INA219 is that it is power sequence resilient. This means that SCRAP can be powered before the COTS avionics or vice-versa, with no adverse effects. In these situations, no more than 0.2μA is expected to leak between the systems. The inclusion of the INA219 also provides the COTS electronics with an additional element of ESD protection, something critical for operation in a dry, dusty environment like Spaceport America. While not a replacement for proper ESD protection and safe handling practices for the COTS electronics, the INA219 can help protect incidental ESD strikes to the battery input and/or the arming switches. 

* ANSI/ESDA/JEDEC Human Body Model: ±4000V
* JEDEC Charged Device Model: ±750V
* Machine Model: ±200V

The electrical ground of SCRAP and the COTS batteries are each independently connected through 20mA quick-response polyfuses, capable of withstanding voltage differentials up to 60V. This will sever the connection between SRAD and COTS systems within 1.5 seconds of excessive current flow. Such a current flow would be indicative of a short elsewhere that may pose a risk to the COTS systems. The self-healing nature of the polyfuses mean that an incidental short during assembly or integration will not permanently disable the system. After being allowed to rest and heal for a short period, the monitoring system will return to normal operation.

The power passthrough section of SCRAP, which handles this monitoring, is isolated from most of the other systems, and only connects to SCRAP electrically through a series of 0R 1206 jumpers. This allows us to separate SCRAP and the COTS electronics at a moment’s notice, in case safety concerns are raised at a later time or the performance/influence of the monitoring system is found to have strayed from its acceptable criteria. 

Related to the above, the flight-ready hardware will be extensively tested. This will include “burn-in” testing with loads connected to SCRAP for 1 continuous week as we monitor its performance, and ensure we are seeing the expected current consumption amongst other criteria. SCRAP will then be subjected to a series of stress tests, including its monitoring systems, before being again put aside for a 1-week continuous load test to ensure its stability post-stressors. Several flight-ready SCRAP boards will be assembled and tested in parallel, with the best-performing one being selected for use in flight. A shortened version of this test will be carried out on SCRAP after it has been transported from New York to New Mexico, to check for any issues that may have occurred in shipping. Spot checks of the system health will also be regularly performed during the integration of the system with the rocket and in the lead-up to launch.

Beyond the INA219 and SCRAP, there is some intrinsic safety to the deployment system for this year’s payload. The last 3 deployable payloads RIT has developed and flown have all been deployed at apogee, and then rely on internal COTS electronics to deploy a drogue and/or main some time after apogee. This year, the payload team is moving to a passive deployment system, where the drogue will be deployed simply by nature of leaving the rocket. This would mean in the extremely unlikely scenario that all the safeguards fail and our monitor somehow impedes the performance of the both of the COTS systems, the payload would still be on a controlled descent, coming down under its drogue parachute.

# Appendices and References
 
## Figure 1: A Computer Render of SCRAP
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/21e2aeb4-9bd8-47b7-8dc6-984d1e29af21)

In the above image, the passthrough monitor is in the top right.
 
## Figure 2: A Close-Up of the Passthrough
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/679a45fe-b802-4e15-a584-42db93687c68)

Note 1: R57, R60, R58, R59 respectively connect the system to SCRAP’s 3.3v rail, system ground, i2C SCL, i2c SDA.

Note 2: R55 and R56 serve as additional jumpers to break the connection to each of the COTS battery’s grounds independently.

Note 3: F6 and F7 are the 20mA polyfuses, connecting battery ground to the monitor’s ground, which is then connected to SCRAP’s ground through R60.

Note 4: The JST PH battery connectors are currently stand-ins, as the team finalizes and verifies connector standards.

In the following 2 figures, please ignore any extraneous copper from pours. The team is currently conducting active reviews and revisions of SCRAP’s copper to minimize EMI-causing and antenna-like geometry, including much of the auto-generated copper.
 
## Figure 3: Isolated 3.3v Copper Pour
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/117efde0-5ed0-4a8c-af3a-11486446aec0)
 
## Figure 4: Isolated Ground Copper Pour
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/b114a238-eb36-4593-88ac-202c28408d2e)

As seen in Figures 3 and 4, the ground and power copper pours underneath and surrounding the passthrough is independent.
 
## Figure 5: INA219 Schematic
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/618fcafa-625c-4074-84f2-3146dd1db87b)

This schematic is nearly identical for both of the INA219s, with the only difference being the connections to the A0 and A1 pins, to set a unique i2C address. A total of 4 INA219s are used on this i2C bus. 2 for monitoring the COTS batteries, and 2 for monitoring each of SCRAP’s batteries.
 
## Figure 6: Connectors and Fuses Schematic
![image](https://github.com/RIT-Launch-Initiative/SCRAP/assets/20119374/aa7adfd7-a9b7-4633-8557-cf35053cf734)

Note that IBAT and OBAT are the nets that go to either side of the INA219’s shunt resistor.
