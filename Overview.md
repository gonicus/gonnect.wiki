<p align="center">
  <img src="media/logo.png" width="410" height="509" alt="GOnnect">
</p>

---

# Overview

_GOnnect_ is an opinionated, simple, easy to use VoIP client, designed for
Linux / _Flatpak_ based installations. It makes use of various Flatpak
portals and is meant to integrate well into modern Desktop Environments
like _KDE_ or _GNOME_.

With _GOnnect_ you can make VoIP calls from your workplace, transfer calls,
make enquiries and hold conferences with a total of three parties. Functions
are also integrated that support your work with telephony. These include:

 * Access to the contacts of colleagues
 * Visualization of the status of contacts (if available)
 * Saving favorites
 * Quick access via the system tray
 * Integration into the desktop search (GNOME only)
 * URL handler for tel/sip
 * Attempt to assign phone numbers based on country and location
 * Toggle queue logins
 * Upgrade to a Jitsi conference
 * Control of media playback

Distributions that support Flatpak and are using GNOME or KDE are known to be
supported. The functions are described in detail below.

## Requirements

_GOnnect_ uses functions of your desktop and the Flatpak portal, including
desktop notifications and the system tray integration. Without notifications,
there is no call signaling and without a system tray, the application always
has to be clicked on to bring the call window to the front - which is not very
convenient.

If you don't agree with these conventions, _GOnnect_ is probably not the right
tool for you.

## Configuration

The app has no configuration dialog for the SIP login. In most organizations,
configurations are provisioned and your VoIP experts are responsible to get
the configuration on your desktop.

Without configuration, the app shuts after a message. This may not be easy
to use for home users, but having complex configuration dialogs that can't
support every feature of SIP, proxies, media, etc. doesn't help much, too.

Head over to the [Configuration](Configuration) section of this document, if you
want to create a configuration.

## Installation

The app is provided as a Flatpack only. This means that it can be installed via
the software management (KDE Discover or GNOME Software).

Open the corresponding software management and search for `GOnnect`. Choose to
install the application and you should be done.

## Preparing the desktop

On KDE desktops, there is already a system tray in the default setting, so you
don't have to do anything here. For GNOME desktops, this functionality must be
enabled:

 1. Open the GNOME "Extensions" App
 2. Activate the Extension `AppIndicator and KStatusNotifierItem Support`
 
Optionally, you can set the _GOnnect_ to be the standard application for handling
telephony. This enables you to click on `tel:` URIs or allow other applications
to open _GOnnect_ when they want to place a call.





Test image
![Overview](media/main-screen.png)

