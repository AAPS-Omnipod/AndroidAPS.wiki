**[0.4](https://github.com/AAPS-Omnipod/AndroidAPS/releases/tag/EROS_0.4)** (current test release)

Note: this release is not backwards compatible with previous versions! Make sure to deactivate your current Pod before exporting your settings and upgrading to 0.4.

- Merged AAPS 2.7.0
- Several pairing and communication improvements based on the latest OpenOmni insights
- Several UI/UX improvements
- Several improvements on accuracy of displayed Pod stats and RL connection status
- Added optional protection to Pod Management screen
- Made expiration advisory alert & low reservoir alert optional and configurable
- Organized Omnipod Plugin preferences
- Added option to suspend Pod
- Improved Setup Wizard for Omnipod (allow to continue Wizard when a RileyLink connection has been established)
- Fixed and improved Local Alerts for Omnipod
- Lots and lots of under the hood improvements
- Fixed #29: AAPS crashes continuously: DST problem?
- Fixed #13: IndexOutOfBoundsException on TBR via SMS 
- Fixed #12: Fix SMS response values for basal rate and duration when setting TBR via SMS
- Fixed #10: Support Temporary Basal Rates with percentage values
- Fixed #8: Pod info response type 2 is decoded incorrectly
- Fixed #4: Improve Pod activation/deactivation wizard
- Fixed #172: Indescriptive error message when trying to insert cannula without an active basal profile
- Fixed #163: Insulin delivery through bolus wizard (including timeshift) incorrectly registered by AAPS
- Fixed #160: When the Pod is suspended, there is no option to resume delivery
- Fixed #157: AAPS shows basal is still being delivered when no Pod is active
- Fixed #149: Bolus treatment is added after bolus completed
- Fixed #141: Omnipod tab is too far to the right
- Fixed #135: Rotating display in Pod activation / deactivation crashes the app
- Fixed #134: Update Pod Mgmt buttons when RL status changes 
- Fixed #133: "No active Pod" notification doesn't automatically disappear after pairing a new Pod
- Fixed #127: Pressing cancel bolus button does not cancel the bolus
- Fixed #126: Omnipod_eros_dev 0.4: Pod address lost and "Communication failed: the Pod is in a wrong state"
- Fixed #119: Profile change during TBR causes undesired insulin delivery
- Fixed #112: Unable to Init Pod
- Fixed #111: Unable to communicate - pod is in wrong state
- Fixed #107: New AAPS-Omnipod "ACTION" tab does not allow resetting "Insuline age" and "Canula age"
- Fixed #91: Pump suspended - can not resume?
- Fixed #74: Bolus duration calculation does not take basal into account
- Fixed #60 (presumably): Priming a pod sometimes fails
- Fixed #53: Swiping in Pod dialogs
... And probably other things that we forgot or didn't create issues for :-)

**0.3** (test release)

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

**0.2** (test release)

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

**0.1**

* First test release