##### How do I install WIMM into Kodi?
From Version **4.1.10** when you install WIMM you also install a repository that allows easy updates to the addon. The updates are propagated within 6 hours of release.

**Installation Instructions**

- Install WIMM:
  - Download the current release under [WiMM Releases](https://github.com/slash2009/XWMM/releases)
  - Go to System > Add-ons
  - Select **[Install from a zip file](http://kodi.wiki/view/HOW-TO:Install_an_Add-on_from_a_zip_file "HOW-TO:Install an Add-on from a zip file")**

- Enable web interface:
  - For Helix go to System > Services > Webserver > Services
  - Enable **Allow control Kodi via HTTP**
  - Set **Web Interface** to WIMM *(optional)*

- Accessing WIMM:
  - If you made WIMM the default web interface open your browser to http://*kodi_ip*:*port*/
  - Otherwise open your browser to http://*xbmc_ip*:*port*/addons/webinterface.WiMM/

***

##### WIMM is not working or I found a bug, what do I do?

What to do if WIMM isn't working, before reporting an issue try the following first:
* [Clear your browsers internet cache](http://www.refreshyourcache.com/).
* Uninstall WIMM ensuring it's completely removed from the addon folder.
* Reinstall the [latest version of WiMM](https://github.com/slash2009/XWMM/releases).
* If that doesn't work [open your browsers javascript console](http://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers) and report any error messages displayed.

All issues should be reported on the [issue tracker](https://github.com/slash2009/XWMM/issues) including the following information:
* Kodi Version (including Operating System).
* WIMM Version.
* Browser Version (including Operating System).
* Which page the error is occurring on.
* A description of the error.
* Any error messages displayed in the [browsers javascript console](http://webmasters.stackexchange.com/questions/8525/how-to-open-the-javascript-console-in-different-browsers).

***
##### I would like to discuss WIMM related information/issues, what do I do?
We offer you currently where you can go and chat with other users and ourselves.

* [WIMM forum thread](http://forum.xbmc.org/showthread.php?tid=188839)
* [##wimm](http://webchat.freenode.net/?channels=##wimm) on freenode

Note: The ##wimm is a **new** channel as such not many users frequent it at the moment. We encourage you to register your nickname with freenode and identify to services when visiting freenode channels.