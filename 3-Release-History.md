
**0.4 (current version)**

_This version can be build from the **omnipod_eros_dev branch**_

* AndroidAPS Version: 2.7.0
* Major changes and redo for better integration with AndroidAPS
* UI/UX improvements in Omnipod UI
* Improved error handling and user notifications
* Alerts when pump is suspended & add button to resume delivery
* Optional & configurable Pod alerts
* Option to gradually increase volume for local alerts
* Suspend/resume delivery buttons in Omnipod tab
* Hide Battery change button
* Show TIR range
* Configurable Low Reservoir Alert & Expiration Advisory Alert
* More reliable info in the Omnipod tab
* Show correct constraint in loop plugin
* Fixed several problems

**[0.3](https://github.com/AAPS-Omnipod/AndroidAPS/releases/tag/EROS_0.3)** (test version)

* AndroidAPS Version: 2.6
* Fixed #100: Tbr is set to 0 by either internal driver or by user but in pod history when refreshed immediately after tbr is set, it shows other values
* Fixed #94: Wrong ui wording in pod stats page
* Fixed #80: Screen layout caps text area while executing Pod de-activation
* Fixed #77: Last connection in Omnipod tab incorrectly updated to 'Now' when communication fails
* Fixed #71: Bolus administered does not show in increments of 0.05
* Fixed #69: Filter selection on the Pod History view is not working
* Fixed #68: POD Tab shows impossible basal rate
* Fixed #66: Init Pod & Deactivate Pod buttons are enabled when RileyLink is not initialized yet
* Fixed #51: Text in deactivate isn't completely visible
* Fixed #15: On start, Pod status is wrong in overview page and Omnipod tab
* Added logging to debug problem with #102
* Added setting to disable Timezone/DST time switch (enabled by default)

**[0.2](https://github.com/AAPS-Omnipod/AndroidAPS/releases/tag/EROS_0.2)** (test version)

* Fixed #28: Field "serial number of pump" in RL stats tab has no value
* Fixed #58: New version available notification frequently pops up
* Fixed #59: Remove the option to disable pump unreachable alerts
* Fixed #61: Mismatch of insulin delivery after stopping bolus
* Fixed #62: Expiration reminders don't match PDM
* Fixed #63: Fix for strange cancel delivery beeps can theoretically break TBR reminder beeps
* Fixed #65: Reset RileyLink config crashes the app
* Fixed #67: Refreshing pod status doesn't detect a Pod fault
* Fixed #76: Incorrect 'Basal values not aligned to hours' notifications
* Pump unreachable alerts threshold is now configurable
* Added logging for #60: Priming a pod sometimes fails
* Added logging for #55: Lot of (incorrect) Time and/or Timezone changed notification
* Added logging to identify some common user mistakes and help debugging

**[0.1](https://github.com/AAPS-Omnipod/AndroidAPS/releases/tag/EROS_0.1)**

* First test version