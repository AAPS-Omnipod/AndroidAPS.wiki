## Why update?

***We recommend both 0.3 and older 0.4 users to upgrade to the latest commit***

The current state of the omnipod_eros_dev branch (commit ef1012173) is intended to be released as 2.7.0-omnipod-0.4.

**What does this mean?**

We feel that early testing has shown that recent omnipod_erod_dev commits are more reliable compared to 0.3 and early 0.4 versions. Also, all known Omnipod bugs have been fixed and all previously planned Omnipod improvements have been implemented. That's why we don't intend to make any changes before the 0.4 release, except for fixing any bug(s) that might be found during further testing.

### Important note

_1. We (still) advise not to use it on human beings: https://github.com/AAPS-Omnipod/AndroidAPS/wiki._

_2. Also, please keep in mind that AndroidAPS is open source software._

_3. Always keep in mind the (AAPS safety instructions) https://androidaps.readthedocs.io/en/latest/EN/Getting-Started/Safety-first.html._

***
Please stay up to date with the latest 0.4 commits and check our Discord channel regularly for important information on updates and/or announcements.
We need thorough testing as much as possible to prepare for release so we encourage you all to update and test, please help.

> **_Note that upgrading from version 0.3 to version 0.4 is not supported!_**
> **_You need to deactivate any active Pod and uninstall version 0.3 before installing version 0.4._**
> **_See "Preparations for installation" below._**
***

## Building the .APK:
For details setting up Android Studio and building see [Building the APK — AndroidAPS 2.7 documentation](https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html)

### You will need to update Android Studio to version 4.0.

##### WARNING: 
* Do ***not*** update Gradle when Android Studio suggest to do so.
* Verify Android SDK 9.0 (Pie) is installed and selected

##### GETTING the code:

Best to re-clone form GitHub to a new directory from https://github.com/AAPS-Omnipod/AndroidAPS.git:
* Open a new project and select "Get from version control".
* Select "Git",  enter the cloning URL and a new empty destination directory

### Getting the latest commit:
* Open Android Studio (AS) 
* Make sure to select the omnipod_eros_dev branch by going through the VCS menu from VCS->Git->Branches, then under Remote Branches select omnipod_eros_dev (or alternatively open the menu at the lower right corner of the AS window).

* From the AS menu, select "View->Tools Windows->version control".
* On the version control window (lower-left) select "Log" and verify you are seeing the latest commits.

### Updating for new commits from GutHub:
* Select VCS->Git->Pull to get the latest commit sources.
* Wait for Gradle to sync.

### Build:
* Wait for Gradle to sync.
* Select "Build->Rebuild Project".

Build should be successful without errors (warnings can be safely ignored)

*  Select "Generate Signed Bundle / APK" to build your new .APK installer file

***

## Preparations for installation:
* De-activate your Pod. You can not take an active Pod from 0.3 to 0.4.
* Export your settings now and store a copy of it in a save place.
* Uninstall version 0.3 and restart your phone.

## Installing:
* Check: did you uninstall?
* Install the version 0.4 .APK file.
* You can import your version 0.3 settings, taking your objectives and most of your settings (but not all). You will get a warning on importing old-format settings, that's ok.
* Activate Omnipod for pump.
(make sure you have the [engineering_mode file](https://github.com/AAPS-Omnipod/AndroidAPS/wiki/5-Known-problems-and-solutions#can-not-select-omnipod-for-pump) in place)
* Check your sensor source.
* Check and update AAPS preferences.
* Check and activate a profile.
* Check the Pod tab: it should say "No pod active". When in doubt, select "Discard Pod".
* Export your settings and keep them in a safe location.

#### You are now ready to start using AAPS:
* Make sure AAPS is receiving sensor data and is connected to Nightscout,
* _Important:_ Recheck your phones settings on battery savings for AndroidAPS (they may be undone with uninstalling 0.3).
* Restart your phone when done.

#### Activate a new Pod.
Make sure to verify AndroidAPS is working as expected.

_Remark:_
After activation of the Pod this may be a good time to do _another_ export of your settings. The resulting settings file will then hold the current state of your Pod. This way you can reimport your settings safely when needed without [loosing you currently active Pod](https://github.com/AAPS-Omnipod/AndroidAPS/wiki/5-Known-problems-and-solutions#can-i-import-my-settings-file-when-on-an-active-pod).

### Note on updating
Once you are running a recent version 0.4 commit but would like to install a version update you can do an 'inplace' update: Exit the application and run the .APK installer for the newer version to update. The application will restart when done.
