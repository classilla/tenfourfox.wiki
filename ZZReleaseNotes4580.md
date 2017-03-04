# Release notes for TenFourFox 45.8.0

45.8.0 is a feature, performance, bugfix and security update for TenFourFox 45. Please read the release notes below for important information on using the browser. We may periodically revise this document with late-breaking information, so check back for updates if you have difficulty.

## System requirements

TenFourFox (hereafter "10.4Fx") requires a G3 Power Macintosh, Mac OS X 10.4.11, 200MB of free disk space and 512MB of RAM. 1GB of RAM and a G4 or G5 processor is strongly recommended. Video playback is likely to be poor on systems slower than 1.25GHz; a G5 is recommended. Mac OS X 10.5.8 is supported. Although the browser may run under Mac OS X Server, it is not currently supported.

Intel Macintoshes are not supported. Although some users have reported success getting the G3 version of 10.4Fx to run under Rosetta, certain features may not work correctly or at all on Intel Macs, and you may need to completely disable JavaScript compilation for it to work with Rosetta (see [[the FAQ|AAATheFAQ]] for more information). Because Apple no longer supports Rosetta and 10.4Fx is not a Universal binary, it will not run under Lion 10.7 or any subsequent version of Mac OS X.

## Before upgrading the browser

**If you are updating from TenFourFox 38 and you use foxboxes,** make sure that all foxboxes are shut down before updating the browser. If you plan to use the browser at the same time as your foxboxes, please start the browser _before_ starting any foxboxes. **If you do not use foxboxes,** no special steps are required.

Otherwise, **if you are updating from TenFourFox 38,** no special steps are required.

**If you are updating from (or still use) Firefox 3.6, your bookmarks may no longer be compatible.** We advise you export your bookmarks to HTML so that you can reimport them into TenFourFox 45 if there is a problem. Before updating, open the Bookmarks Organizer in Firefox 3.6 by pressing Command-Shift-B, click the "star" Import &amp; Backup button and choose `Export HTML...` to save them to HTML. If your bookmarks fail to transfer to TenFourFox 45, press Command-Shift-B again (this time, in TenFourFox), click the "star" icon, select `Import Bookmarks from HTML...`, and choose your backed-up HTML bookmarks. You should not use Firefox 3.6 if you are using a current version of TenFourFox, as **_you will lose data_ by switching back and forth between Firefox 3.6 and TenFourFox 45, and doing so is not supported with _any_ version of TenFourFox.**

## Getting TenFourFox

Make sure you select the appropriate build for your Mac from the [main site download page](http://www.tenfourfox.com/). The G3 version will run on any supported Macintosh, but it will not take advantage of the additional features of G4 or G5 processors. The G4 and G5 versions will not run at all on a G3, and the G5 version will perform badly or crash on non-G5 Macintoshes.

All current downloads are hosted on SourceForge. We strongly recommend getting the most recent version directly from [the main TenFourFox website](http://www.tenfourfox.com), but you can also browse files in the [TenFourFox SourceForge repository](https://sourceforge.net/projects/tenfourfox/files/) if you prefer.

If you are using a G4, you should try to choose the correct version for your processor generation (7400 or 7450 "G4e") as performance may be impaired if you run the wrong one. [[If you don't know which type you have, we can help.|WhichVersion]]

If you are in a high security environment, on a network where the integrity of your downloads cannot be guaranteed, or just want to verify the browser downloaded correctly, you can [[certify the integrity of your copy of TenFourFox with a checksum|Hashes]].

## TenFourFox 45 is equivalent to Firefox 45

TenFourFox uses modified Firefox source code, rewritten to remain compatible with Mac OS X v10.4 and the Power Macintosh. It also contains specific optimizations and special features for PowerPC processors. For this reason, it is not exactly the same as Firefox. However, it is intended to be as compatible with it as possible, including most add-ons and most standard features. You can treat 10.4Fx 45 as equivalent with Firefox 45 in most circumstances, with specific exceptions noted below.

Note that add-ons which require an Intel Macintosh will not work with TenFourFox, even if they are otherwise compatible with Firefox 45, and add-ons that require 10.5 Leopard (or higher) may not be compatible with TenFourFox running on Mac OS X 10.4 Tiger, even if they are compatible with PowerPC.

## This branch of TenFourFox is the stable version

Starting with Firefox 10, Mozilla began offering an extended support release version of Firefox ("Firefox ESR") intended for environments where users are unable to use rapid-release versions of Firefox due to policy or technical constraints. This ESR is the basis of the TenFourFox stable branch.

The current ESR release is based on Firefox 45. 10.4Fx 45.x is based on this extended support release and is intended for users who wish to remain with a stable browser core. The stable branch will continue to receive bugfixes and security updates, but will not receive new Firefox features (though it will receive new 10.4Fx-specific features judged important for our legacy users as those features become available).

**We recommend this version for most of our users.** If you wish to help test our continuing maintenance efforts, you can try the unstable branch, which adds additional features for testing. The unstable branch does have bugs and is recommended only for advanced users. For more information, see the [TenFourFox Development blog](http://tenfourfox.blogspot.com).

## TenFourFox no longer supports plugins or Flash

Plugins on PowerPC are of special concern because Mozilla is making updates to their plugin architecture which may require the plugins themselves to be updated, and there are certain difficult-to-correct bugs with them already on Tiger. Most importantly, QuickTime, Java and Adobe Flash for PowerPC are no longer maintained and have known security risks that can crash, perform malicious operations or leak data, and Flash 10.1 is rapidly becoming unsupported by many applications.

[[For these and other reasons|PluginsNoLongerSupported]], TenFourFox does not run plugins and they cannot be enabled. Bug reports will no longer be accepted. Sites will now act as if no plugins were installed at all. Earlier versions that allowed an undocumented plugin support mode are no longer supported.

For Internet video, TenFourFox natively plays WebM on sites such as YouTube. To play H.264 content we now recommend the use of TenFourFox's optional [[QuickTime Enabler|QuickTimeEnabler]]. This allows many videos to be handled in QuickTime Player directly.

You can also download videos for separate viewing using [Perian](http://www.perian.org/) and any of the available video download add-ons for Firefox.

For sites that absolutely will not work without Flash or other plugins, a tool such as [SandboxSafari](http://www.floodgap.com/software/sandboxsafari/) may make it possible to run those plugins more safely outside of the browser.

Please note we cannot offer user support for these alternatives ourselves. [[Here is a more in-depth explanation of this policy and other workarounds.|PluginsNoLongerSupported]]

## New in this version of TenFourFox

* Built-in support for changing user agents for sites that refuse to work with TenFourFox ([issue 356](/classilla/tenfourfox/issues/356)), accessible from the TenFourFox preferences pane (go to `TenFourFox`, `Preferences...` and select the `TenFourFox` tab at left). Five additional agents are predefined.

## Fixed in this version of TenFourFox

* All security and stability fixes from Firefox ESR 45.8.0.
* Improvements to the efficiency of machine code generated by our custom PowerPC JavaScript JIT ([issue 345](/classilla/tenfourfox/issues/345)).
* Font fallback and selection speed is improved ([issue 352](/classilla/tenfourfox/issues/352), Mozilla bug 1188802).
* Font rendering speed is improved ([issue 357](/classilla/tenfourfox/issues/357)).
* Additional JavaScript UI-facing telemetry has been disabled ([issue 354](/classilla/tenfourfox/issues/354)), reducing pauses in the browser interface.
* The font blacklist has been updated ([issue 347](/classilla/tenfourfox/issues/347)), fixing most pages on Apple's web site and certain other affected sites.
* Certain fonts misrendered with very large spaces have been mitigated ([issue 355](/classilla/tenfourfox/issues/355)).
* Certain sites with abnormally long JavaScript execution times now properly terminate earlier ([issue 348](/classilla/tenfourfox/issues/348)).
* All remaining conformance failures in the JavaScript test suite have been fixed ([issue 246](/classilla/tenfourfox/issues/246), [issue 346](/classilla/tenfourfox/issues/346),
[issue 349](/classilla/tenfourfox/issues/349),
[issue 350](/classilla/tenfourfox/issues/350)).

## Known issues specific to this version of TenFourFox

* Amazon Music tracks are abnormally slow to switch.
* Some users have reported difficulty changing the default search engine.

## Known issues specific to TenFourFox

If you don't see your problem here, [[please consult the FAQ|AAATheFAQ]] before [filing a report at Tenderapp](http://tenfourfox.tenderapp.com/):

* **Remember: Plugins do not work in TenFourFox and cannot be enabled.** [[Here is an explanation and suggested workarounds.|PluginsNoLongerSupported]]
* Starting in version 38, the new tab page is always blank for technical reasons.
* Starting in version 38, the default search provider is now Yahoo, not Google. You can change it back from the preferences page.
* TenFourFox intentionally uses a different chrome for windows and dialogue boxes than prior versions or the official Mac Firefox.
* Bitmap-only fonts (usually Type 1 PostScript) cannot be used by the 10.4Fx font renderer and are automatically ignored by the browser. A fallback font will be used in their place.
* Personas and certain custom skins may hide the "traffic light" window buttons, but they are still present and will work if hovered over or clicked on ([issue 247](/classilla/tenfourfox/issues/247)).
* The "traffic light" buttons are misplaced on private browsing windows if the title bar is enabled (not the default). They function normally otherwise.
* Not all webcams are supported; in addition, multiple webcams may not all appear depending on how they are connected ([issue 221](/classilla/tenfourox/issues/221)). [[Here is a list of supported webcam devices.|VideoDeviceSupport]]
* 10.4Fx does not currently support WebGL, WebRTC, the Web Speech API or the webapp runtime, and scripts such as Arabic or Indic requiring glyph reordering or language-specific ligatures may not appear correctly without OpenType fonts. See [issue 5](/classilla/tenfourfox/issues/5) for more information.
* Printing may crash the browser on Mac OS X Tiger Server ([issue 279](/classilla/tenfourfox/issues/279)). Please note that Mac OS X Server is not supported currently.
* Crash reporting is intentionally disabled to avoid polluting Mozilla's crash tracking system with our reports. Please use your system's crash logs if you are reporting a reproducible crash. **Crashes that cannot be reproduced cannot be fixed, so please include detailed instructions with your report.**
* Although 10.4Fx will tell you when an update is available, you must download updates manually at this time. 

You are welcome to report other bugs that you find. However, please do not report Mozilla bugs to us. If the bug or crash occurs in both the official Mozilla Firefox ESR 45 (_3.6 doesn't count!_) and in 10.4Fx, this is a Mozilla bug, and you should file it at Bugzilla. **You must test your bug in both places -- bugs that are not confirmed to be part of 10.4Fx will be marked invalid so that we can keep our task list focused.** [This is the current list of known issues.](/classilla/tenfourfox/issues)