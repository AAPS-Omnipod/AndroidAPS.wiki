# Setup Instructions

## Prerequisites

* You will need a 433MHz RileyLink device with correct firmware (minimal 2.2). This is the default shipped firmware (if you bought the RL recently), so it should work out-of-the-box.
* If you are an existing AndroidAPS user, please back up your settings first and restore these once you have installed our test version of AAPS.
* Do not pair RileyLink with your phone through you phone's Bluetooth settings. You should do this in AAPS. If you paired your RL through the phone's Bluetooth settings, then AAPS won't be able to find it.
* Disable Auto-rotate on your phone
* Check that you have any BT watchdogs disabled (in Xdrip and any application that uses BT)
* Disable Power Management for AndroidAPS, and for BlueTooth (if your phone has it) If your phone doesn't allow disabling of Power Managment, you might have problems with running the driver. Please check our compatibility list and get one of supported phones.

## Installing

* Install AndroidAps on your phone. You should do so by following the instructions for building from the AAPS docs, but use our current test version (shown above) to build with instead of the main (Milos') repository.
* Enable engineering mode on AAPS (This will make Omnipod option visible in Pumps) as described in these instructions.
* Use the Setup wizard to selected Omnipod as your pump. You can then configure your Rileylink.
* In AAPS go to Maintenance and select Log settings, disable option "Autosense" (this options produces a lot of entries, which creates big log files, and data there is not important for Omnipod testing), and enable PUMP, PUMPCOMM, PUMPBTCOMM

## Using AAPS with Omnipod

When you followed the Setup instructions, you should have an 'Omnipod' tab in AAPS. It might take a few minutes for this tab to become visible. In the Omnipod tab, you will see the status of your Pod. You can use the POD MGMT button in the bottom of this tab to set up a new Pod or to deactivate it. It also has a 'History' option, where you can review all commands that are sent to the pod. You can use the Plugin preferences of the Omnipod tab to configure beeps. We strongly advice to have all beeps enabled in the testing phase.

# What to do if I loose connection to RileyLink and/or Pod

1. Go to Omnipod Tab, click Refresh
2. Disable Bluetooth, wait 10s and enable it again. This will force reconnecting to RileyLink (won't work on Samsung with 9.x or 10.x Android)
3. Reset RileyLink (turn off wait 10s and turn on), after you do that do not forget to run "Reset RileyLink Config" action
4. Try 3 and 2 together (you don't need to call the action)
5. Reset RileyLink and reset phone