After installation you must complete the settings, most important your Tesla account details in the Settings Tab.

### Settings Tab
With V3.0 the plugin requires an initial Refresh Token rather than the Tesla email and password. There are several options to obtain the Initial Token
* from https://tesla-info.com/tesla-token.php (tested by nyself)
* Or from App for IOs https://apps.apple.com/us/app/auth-app-for-tesla/id1552058613
* Or Andriod App https://play.google.com/store/apps/details?id=net.leveugle.teslatokens
* Or TeslaAuth for macOS, Linux or Windows https://github.com/adriankumpf/tesla_auth

Copy the Refresh Token obtained in the Initial Token field. Click out of the field and the plugin will try to connect. The first action if to get a new set of Tokens using the refresh token entered. After each attempt the Initial Token field will be erased.

![settings](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_settings.png)

Most setting have to do with the polling. This because we want to let the Tesla go in to sleep status as much as possible to minimize the vampire battery loss. For all polling except the Daily poll, the car will not be polled if asleep, only when awake. 
* The Daily Poll is the only forced poll that will wake the car if needed and get the latest status once a day.
* The Daily Poll Time, the time for the Daily Poll.
* Poll Interval; Idle, the number of minutes to poll when car is considered idle or parked with everything closed. This cannot be quicker than 15 minutes or else the car would stay awake.
* Poll Interval; Charging > 1 hr, the interval if charging and renaming charge time is more than on hour.
* Poll Interval; Charging < 1 hr, the interval if charging and renaming charge time is less than on hour. Note that the car will stay awake when charging.
* Poll Interval; Active, When car is unlocked, climate control is on, sentry mode is active, or during a software update.
* Poll Interval; Moving, when the car is moving.
* Standard Charge Limit, the percent to charge the battery to for normal charge settings. The values are as is because Tesla does not allow below 50% and does not recommend over 90%.
* Log Level. Standard level for normal use. Only use higher level if there are problems with the plugin.

### Control Tab
The Control Tab is typically used to start and stop charging or climate control. Stop charge will only work if battery level is at least 51%. The Refresh button will wake up the car and poll it for the current status. If Auto Software is set to Yes, the plugin will check for new software being available and automatically start the update process (the may move to the Settings Tab in a future release).

![control](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_control.png)

### Status Tab
Once all settings are correct and your car got polled successful the status will be populated as shown here. 

![status](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_status.png)
