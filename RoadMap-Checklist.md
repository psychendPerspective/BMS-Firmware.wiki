Welcome to the Xanadu BMS-Firmware RoadMap Checklist!
1. Add Cycle Count implementation and SoH algorithm
2. Implement Ah and Wh counter
3. Store state variables in SD card state logging, and read state variables during start up (Cycle count, SoH, SoC, Ah, Wh counters)
3. Implement SoC with EKF
4. RTC addition 
5. SD card logging with file creation based on RTC
5. Save SoC to EEPROM and read from EEPROM when flash memory hasn't changed
6. Implement config of added feautures to Xanadu-BMS-Tool : Config RTC, SoC algorithm method, SD card log extraction, etc from the tool.
7. Change code architecture, Implement lower power consumption modes, reduce polling/blocking code
7. Migrate codebase to ChibiOS/NuttX
