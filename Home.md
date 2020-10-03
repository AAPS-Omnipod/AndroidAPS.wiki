# AndroidAPS wiki for Eros pods
This project targets Eros generation pods (not Dash).
Use of the AndroidAPS for Omnipod (referred throughout these pages as AAPS, AAPS-Eros, AAPS-Omnipod) requires a [433MHz RileLink](https://getrileylink.org/product/rileylink433) which is the bridge to communicate with Eros generation pods. 

## Current development & test version

The current development version is 0.4 (based on AAPS 2.7), which can be found at https://github.com/AAPS-Omnipod/AndroidAPS under the _omnipod_eros_dev_ branch - this will soon be released as 0.4 and is [recommended for everyone testing](https://github.com/AAPS-Omnipod/AndroidAPS/wiki/4-Notes-on-updating-from-version-0.3-to-0.4).

### Important note

_1. We advise not to use it on human beings: https://github.com/AAPS-Omnipod/AndroidAPS/wiki._

_2. Also, please keep in mind that AndroidAPS is open source software._

_3. Always keep in mind the (AAPS safety instructions) https://androidaps.readthedocs.io/en/latest/EN/Getting-Started/Safety-first.html._

## List of Eros test setups

If you are testing, please enter your test setup here, just so that we know on what its being tested... https://docs.google.com/spreadsheets/d/1eNtXAWwrdVtDvsvXaR_72wgT9ICjZPNEBq8DbitCv_4/edit#gid=0

## How can I communicate with the developers?
Most of the communication happens on our omnipod-eros-testers channel on the WeAreNotWaiting Discord server.
It is accessible to _both users and developers_ to answer question or discuss usage of AndroidAPS-Omnipod.
Use the invite link below to join this channel:

* [Join the omnipod-eros-testing channel on Discord](https://discord.gg/NhEUtzr)

## Setup

For details on installing AndroidAPS on your phone see the [setup instructions](https://github.com/AAPS-Omnipod/AndroidAPS/wiki/2-Setup-Instructions)

## Known 'major' issues and workarounds

There are a few issues that we consider major issues. Please review these issues and corresponding workarounds below. There is no need to report these as we are obviously aware of them. We will look into fixing them properly in future test versions. **If you find any other issue, please review all open Github issues before reporting, as there are a few smaller issues that are not in the list below.**

* It might happen that you can't continue the setup wizard after selecting Omnipod. If this is the case, please select Virtual Pump and finish the wizard, and when you completed the wizard, go to Config Builder, select Omnipod and configure.

* On startup, the Overview tab will show a yellow warning saying that the pump is suspended. Please click on the Omnipod tab and then return to the Overview tab to make this message disappear. Likewise, you can sometimes incorrectly get a 'No active pod' notification, which you can make disappear in the same manner.

* In the Init pod and Deactivate pod dialogs, it is possible to swipe to navigate trough the steps. **You should not do this. You could fault your pod if you do. Only use the buttons to navigate.**

* Sometimes AAPS will lose connection to the RileyLink, although the connection indication light on your RileyLink could still be green. You will receive a Pump unreachable warning when this happens (after half an hour). To reconnect, please forcefully close the application through the Android settings or reboot your phone.

For more also see the technical [FAQ wiki page](https://github.com/AAPS-Omnipod/AndroidAPS/wiki/1-FAQ)

