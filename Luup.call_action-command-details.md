You can use the following luup.call_action commands in scenes LUUP code or your own plug ins:

* flashLights
* honkHorn
* lockDoors
* unlockDoors
* unlockFrunc
* unlockTrunc
* lockTrunc; only if car supports
* openChargePort
* closeChargePort
* ventSunroof; only if car supports
* closeSunroof; only if car supports
* ventWindows; only if car supports
* closeWindows; only if car supports
* prepareDeparture; stops charging if on, and unlocks car so you can remove charge cable. Use just before departure.
* startCharge
* stopCharge; Stop charge will only work if battery level is at least 51%
* setChargeLimit; Parameter newTargetValue, value 50-100. Charge limit cannot be below 50%
* setStandardChargeLimit
* setMaximumChargeLimit; Use only when 100% charge is required or battery life can be limited.
* startClimate
* stopClimate
* startSentryMode
* stopSentryMode
* setTemperature; Parameter newTargetValue. Sets climate control temperature. Sets same value for driver and passenger.
* updateSoftware; update car sofware is ready to install.
* setAutoSoftwareInstall; Paramater newTargetValue (0/1/). When 1 new car software will auto install when available.
* Poll; Wake the car and poll for current status.
* Login; Force a new login to the Tesla server.