# Overview

Mokosuite is a set of applications written in C using Elementary widgets.

**This project aims to unify the way applications for the Openmoko Freerunner are developed, trying to make one UI design and (possibly) one or more reference API.**

***
# The desktop environment

Mokosuite includes a minimal desktop environment, made up of:

* a [**minimalistic WM**](MokoWM "MokoWM")
* a [**desktop**](MokoHome "MokoHome")
* a [**panel**](MokoPanel "MokoPanel")
* a **launcher** (included with the desktop)
* a **virtual keyboard** (included with the window manager)
* **screensaver**/idle screen (included with the panel)

***
# The phone stack UI

Other applications included:

* [phone application](MokoPhone "MokoPhone")
* [settings application](MokoSettings "MokoSettings")
* [messages application](MokoMessages "MokoMessages")


Implementation of phone functionalities are still minimal, but it can be used as a daily phone.
You need to remove phonefsod from boot scripts or you may experience problems with the phone application.

In order to have a better experience with the virtual keyboard, you should install the input method module also, named mokowm-imf-ecore.

***
# Download

Source code is hosted here, on gitorious.

>`git clone http://git.gitorious.org/mokosuite2/appbunch.git`
>`git clone http://git.gitorious.org/mokosuite2/mokohome.git`
>`git clone http://git.gitorious.org/mokosuite2/mokopanel.git`
>`git clone http://git.gitorious.org/mokosuite2/mokophone.git`
>`git clone http://git.gitorious.org/mokosuite2/mokomessages.git`
>`git clone http://git.gitorious.org/mokosuite2/mokowm.git`
>`git clone http://git.gitorious.org/mokosuite2/mokowm-imf-ecore.git`

***
# Installation

All the packages are in SHR-unstable feeds, so just type in a terminal:
>` opkg install mokowm mokosuite2 mokohome mokopanel mokophone mokomessages mokowm-imf-ecore`

The phone application conflicts with phonefsod, so either remove the package:
>`opkg remove phonefsod`

or disable it at boot:
>`update-rc.d -f phonefsod remove`

***
# Donations

Of course like any other big project, Mokosuite takes time and effort. Donations are very well accepted :-) ==>> [Donate](https://www.paypal.com/cgi-bin/webscr?cmd=_donations&business=EDR3B55N3UZAJ&lc=US&item_name=Mokosuite+donation&item_number=mokosuite&currency_code=EUR&bn=PP%2dDonationsBF%3abtn_donate_LG%2egif%3aNonHosted) <<==