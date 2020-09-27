
This page in intended to present possible hints and/or solutions for solving general problems with using AndroidAPS-Omnipod

### I can not select Omnipod for pump.
* Make sure AndroidAPS is running in "_developer mode_" by placing a file named "_engineering_mode_" at the location where logfiles are stored:

      "Android/data.info.nightscout.androidaps/files"

      The "_engineering_mode_" (note: no file extension) can be just any file.
  Hint: copy/rename an existing logfile to "_engineering_mode_".

  Make sure to restart AndroidAPS for it to find the file and go into "developer mode"

### I can not find my settings file.
* Settings files will be stored on your phone in the directory "AAPS".

### Where are the logfiles (and how to send them)
TODO: explain how to send

* The logfiles are located on your phone in the directory "Android/data.info.nightscout.androidaps/files".

### How to configure battery savings.
TODO:

Setting proper battery savings is important to prevent your Phone's OS to suspend AndroidAPS and related app's and services when your phone is not being used. On the phone, go to settings and disable battery savings for:

* AndroidAPS
* xDrip or patched Dexcom app
* Bluetooth system app

Alternatively, fully disable all battery savings on the phone.
As a result your battery may drain faster but it is a good way to find out if battery savings is the problem.

### Getting pump unreachable alerts several time a day or at night.
TODO:
* Can be a problem related to battery savings.

### AAPS is connected, but can not communicate with the pump.
TODO: 
1. Restart AAPS.
2. Restart Phone.
3. Reset RL (switch on/off).

### AAPS is not getting BG values from xDrip.
TODO:
* Can be caused by Nightscout issues.

   * Make sure your Nightscout site is operating as expected.
   * On xDrip+ check the connection to your Nightscout site. Nightscout should display recent BG values.

* You specific phone Brans/model/OS may be having BT issues causing problems to connect both RL and your sensor source.
  Check if your phone is on the list of phone that have been tested to work for other users (see wiki home page)

### My problem is not listed here.
* Join our the Discord channel and ask for help.
* Report your issue on GitHub

### My problem is not listed here but I found the solution.
* Join our the Discord channel and share this information.
* Remind us to add your solution to this list.
