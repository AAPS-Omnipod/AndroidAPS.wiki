## Why update?

***We recommend both 0.3 and early 0.4 test version users to upgrade to the latest version 0.4 as soon as possible***

**What does this mean?**

We feel that testing has shown that version 0.4 is more reliable compared to 0.3 and early 0.4 tests versions.
Also known Omnipod bugs have been fixed and all previously planned Omnipod improvements have been implemented.

### Important note

_1. We (still) advise not to use it on human beings: https://github.com/AAPS-Omnipod/AndroidAPS/wiki_

_2. Also, please keep in mind that AndroidAPS is open source software._

_3. Always keep in mind the (AAPS safety instructions) https://androidaps.readthedocs.io/en/latest/EN/Getting-Started/Safety-first.html._

***
Please stay up to date with the latest on version 0.4 and check our Discord channel regularly for important information on updates and/or announcements.
We need thorough testing as much as possible so we encourage you all to test, please help.

> **(!)_Note that upgrading from version 0.3 to version 0.4 is not 'supported':_**
> **_You need to deactivate any active Pod and uninstall version 0.3 before installing version 0.4._**
> **_See "Preparations for installation" below._**
***

## Building the .APK:
For details setting up Android Studio and building see [Building the APK — AndroidAPS 2.7 documentation](https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html)

Instruction below are specific for building AndroidAPS 2.7.0-Omnipod-0.4 from the **omnipod_eros** branche at https://github.com/AAPS-Omnipod/AndroidAPS.git

_This document assumes the user is familiar with building AndroidAPS and has setup a PC running Android Studio and created a key store for building .apk installer files. Please read AndroidAPS documentation for details._

For building you need to go through the following steps:

1. Clone form Git to a new empty directory from https://github.com/AAPS-Omnipod/AndroidAPS.git (default branch)
2. Let Gradle sync, configure for building.
3. Menu->Build->Rebuild the project to make sure it compiles without errors.
4. Menu->Build->Generate Signed APK.
5. Install.

For detailed instructions, please read on...

### You will need to update Android Studio to version 4.0.

##### WARNING: 
* Do ***not*** update Gradle when Android Studio suggest to do so.
* Verify the Android SDK 9.0 (Pie) is installed and selected.

##### GETTING the code:

Best to re-clone form GitHub to a _new directory_ from https://github.com/AAPS-Omnipod/AndroidAPS.git:
* Open a new project and select "Get from version control".
* Select "Git", enter the cloning URL and a new empty destination directory

      Wait for Gradle to sync (this may take a while - be patient)
      Android Studio may inform you on plugin updates being available: **ignore for now!**

* When Gradle is done syncing, you may have a message on "Outdated Bundled Kotlin Compiler":
If so, choose "update".

      After updating close Androids Studio and then re-open.
      Gradle will start resyncing the projects. Wait until it is finished. This may take a while - be patient and wait until it says it is done...

### Checking the latest commit:
* Open Android Studio (AS) 
* Make sure the active branch is _omnipod_eros_ branch

 This is the default branch. Look at the right-bottom corner of the Android Studio Window. It should say "omnipod_eros"

      _Optional_: When needed you can select an alternate branch by going through the VCS menu from VCS->Git->Branches,
      then under Remote Branches select omnipod_eros (or alternatively open the menu at the lower right corner of the AS window).

* From the AS menu, select "View->Tools Windows->version control".
* On the version control window (lower-left) select "Log" and verify you are seeing the latest commits.

#### You may skip this step unless you need to update your existing project for a newer version commit:
To update for new commits from GitHub, select Menu->VCS->Git->Pull to get the latest commit sources.

### Build the project
* Wait for Gradle to sync.
* Select "Menu->Build->Rebuild Project" to rebuild the project

When done you should see a "BUILD SUCCESFULL"
Build should be successful without errors (warnings can be safely ignored)

### Generate the .APK installer files
*  Select "Menu->Generate Signed Bundle / APK" to build your new .APK installer file.
For details see the AndroidAPS documentation on [generate-signed-apk](https://androidaps.readthedocs.io/en/latest/EN/Installing-AndroidAPS/Building-APK.html#generate-signed-apk)

Done!

You are now ready to move your newly build .APK installer files to your phone for installing.

***

## Preparations for installation:
_Only in case you are already running the release version 0.4_ and need to update to a newer version you may choose to do an update install (Please see the note at the end of this document). Otherwise carefully follow the instructions below:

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

# Note on updating your current version 0.4 installation
Once you are running the release version 0.4 and would like to install a version update you can do an 'inplace' update: 

* Make sure you build the .APK installer with the same signing key used to sign your current installation.
* Export your current settings, just in case.
* Exit the application and run the .APK installer for the newer version to update. 

The application will restart when done.
