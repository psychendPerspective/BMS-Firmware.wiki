Welcome to the Xanadu BMS-Firmware RoadMap Checklist!

1. Add Cycle Count implementation and SoH algorithm
2. Implement Ah and Wh counter
3. Store state variables in SD card state logging, and read state variables during start up (Cycle count, SoH, SoC, Ah, Wh counters)
4. Internal resistance measurement algorithm
5. Implement equivalent cirucit model representation
4. Implement SoC with EKF
5. RTC addition 
6. SD card logging with file creation based on RTC
7. Save SoC to EEPROM and read from EEPROM when flash memory hasn't changed
8. Implement config of added feautures to Xanadu-BMS-Tool : Config RTC, SoC algorithm method, SD card log extraction, etc from the tool.
9. Change code architecture, Implement lower power consumption modes, reduce polling/blocking code
10. Migrate codebase to ChibiOS/NuttX
