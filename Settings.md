After installation you must complete the settings, most important your Tesla account details. After both are populated the plugin will try to connect. If that succeeds the message "Check UID/PWD in settings" should disappear (not on Vera firmware order than 7.0.30, then a luup reload is needed to clear messages).

### Settings Tab
![settings](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_settings.png)

Most setting have to do with the polling. This because we want to let the Tesla go in to sleep status as much as possible to minimize the vampire battery loss. For all polling except the Daily poll, the car will not be polled if asleep, only when awake. 
* The Daily Poll is the only forced poll that will wake the car if needed and get the latest status once a day.
* The Daily Poll Time, the time for the Daily Poll.
* Poll Interval; Idle, the number of minutes to poll when car is considered idle or parked with everything closed. This cannot be quicker than 15 minutes or else the car would stay awake.
* Poll Interval; Charging > 1 hr, the interval if charging and renaming charge time is more than on hour.
* Poll Interval; Charging < 1 hr, the interval if charging and renaming charge time is less than on hour. Note that the car will stay awake when charging.
* Poll Interval; Active, When car is unlocked, climate control is on, or during a software update.
* Poll Interval; Moving, when the car is moving.
* Standard Charge Limit, the percent to charge the battery to for normal charge settings. The values are as is because Tesla does not allow below 50% and does not recommend over 90%.
* Log Level. Standard level for normal use. Only use higher level if there are problems wiht the plugin.

### Control Tab
![control](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_control.png)

### Status Tab
![status](https://raw.githubusercontent.com/reneboer/wikiImages/master/TSC_status.png)
