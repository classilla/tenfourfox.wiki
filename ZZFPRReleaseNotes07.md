_This document covers a beta release and is subject to change_

# Release notes for TenFourFox Feature Parity Release 7

TenFourFox FPR7 is a feature, bugfix, performance and security update. Please read the release notes below for important information on using the browser. We may periodically revise this document with late-breaking information, so check back for updates if you have difficulty.

## System requirements

TenFourFox (hereafter "10.4Fx") requires a G3 Power Macintosh, Mac OS X 10.4.11, 200MB of free disk space and 512MB of RAM. 1GB of RAM and a G4 or G5 processor is strongly recommended. Video playback is likely to be poor on systems slower than 1.25GHz; a G5 is recommended. Mac OS X 10.5.8 is supported. Although the browser may run under Mac OS X Server, it is not currently supported.

Intel Macintoshes are not supported. Although some users have reported success getting the G3 version of 10.4Fx to run under Rosetta, certain features may not work correctly or at all on Intel Macs, and you may need to completely disable JavaScript compilation for it to work with Rosetta (see [[the FAQ|AAATheFAQ]] for more information). Because Apple no longer supports Rosetta and 10.4Fx is not a Universal binary, it will not run under Lion 10.7 or any subsequent version of Mac OS X or macOS.

## Before upgrading the browser

**If you are updating from TenFourFox 38 or 45 and you use foxboxes,** make sure that all foxboxes are shut down before updating the browser. If you plan to use the browser at the same time as your foxboxes, please start the browser _before_ starting any foxboxes. **If you do not use foxboxes,** no special steps are required.

Otherwise, **if you are updating from TenFourFox 38 or 45,** no special steps are required.

**If you are updating from (or still use) Firefox 3.6, your bookmarks may no longer be compatible.** We advise you export your bookmarks to HTML so that you can reimport them into TenFourFox if there is a problem. Before updating, open the Bookmarks Organizer in Firefox 3.6 by pressing Command-Shift-B, click the "star" Import &amp; Backup button and choose `Export HTML...` to save them to HTML. If your bookmarks fail to transfer to the new version of TenFourFox, press Command-Shift-B again (this time, in TenFourFox), click the "star" icon, select `Import Bookmarks from HTML...`, and choose your backed-up HTML bookmarks. You should not use Firefox 3.6 if you are using a current version of TenFourFox, as **_you will lose data_ by switching back and forth between Firefox 3.6 and TenFourFox, and doing so is not supported with _any_ version of the browser.**

## Getting TenFourFox

Make sure you select the appropriate build for your Mac from the [main site download page](http://www.tenfourfox.com/). The G3 version will run on any supported Macintosh, but it will not take advantage of the additional features of G4 or G5 processors. The G4 and G5 versions will not run at all on a G3, and the G5 version will perform badly or crash on non-G5 Macintoshes.

All current downloads are hosted on SourceForge. We recommend getting the most recent version directly from [the main TenFourFox website](http://www.tenfourfox.com), but you can also browse files in the secure [TenFourFox SourceForge repository](https://sourceforge.net/projects/tenfourfox/files/) if you prefer.

If you are using a G4, you should try to choose the correct version for your processor generation (7400 or 7450 "G4e") as performance may be impaired if you run the wrong one. [[If you don't know which type you have, we can help.|WhichVersion]]

If you are in a high security environment, on a network where the integrity of your downloads cannot be guaranteed, or just want to verify the browser downloaded correctly, you can [[certify the integrity of your copy of TenFourFox with a checksum|Hashes]].

## TenFourFox is a fork of Firefox

TenFourFox uses modified Firefox source code, rewritten to remain compatible with Mac OS X v10.4 and the Power Macintosh. It also contains specific optimizations and special features for PowerPC processors. For this reason, it is not exactly the same as Firefox. However, it is intended to be as compatible with it as possible, including most add-ons and most standard features. Because its foundation is based on what was originally Firefox 45, you can treat 10.4Fx as a superset of Firefox 45 under most circumstances and it is generally compatible with Firefox 45, with specific exceptions noted below.

Note that add-ons which require an Intel Macintosh will not work with TenFourFox, even if they are otherwise compatible with Firefox 45, and add-ons that require 10.5 Leopard (or higher) may not be compatible with TenFourFox running on Mac OS X 10.4 Tiger, even if they are compatible with PowerPC. In addition, add-ons based on WebExtensions are not compatible with any version of TenFourFox.

## TenFourFox does not support plugins or Flash

Plugins on PowerPC are of special concern because Mozilla is making updates to their plugin architecture which may require the plugins themselves to be updated, and there are certain difficult-to-correct bugs with them already on Tiger. Most importantly, QuickTime, Java and Adobe Flash for PowerPC are no longer maintained and have known security risks that can crash, perform malicious operations or leak data, and Flash 10.1 is rapidly becoming unsupported by many applications.

[[For these and other reasons|PluginsNoLongerSupported]], TenFourFox does not run plugins and they cannot be enabled. Bug reports will not be accepted. Sites will now act as if no plugins were installed at all. Earlier versions that allowed an undocumented plugin support mode are no longer supported.

For Internet video, TenFourFox natively plays WebM (both VP8 and VP9) on sites such as YouTube. To play H.264 content we now recommend the use of TenFourFox's optional [[QuickTime Enabler|QuickTimeEnabler]]. This allows many videos to be handled in QuickTime Player directly.

You can also download videos for separate viewing using [Perian](http://www.perian.org/) and any of the available video download add-ons for Firefox.

For sites that absolutely will not work without Flash or other plugins, a tool such as [SandboxSafari](http://www.floodgap.com/software/sandboxsafari/) may make it possible to run those plugins more safely outside of the browser.

Please note we cannot offer user support for these alternatives ourselves. [[Here is a more in-depth explanation of this policy and other workarounds.|PluginsNoLongerSupported]]

## What's new in this version of TenFourFox

* Support for basic adblock ([issue 469](/classilla/tenfourfox/issues/469)), allowing the browser to block many nuisance ads, tracking scripts, cryptominers, adblocker-blockers and other JavaScript-based malware without an add-on. This reduces memory usage, improves browser performance and enhances your privacy and security. If you are using an adblocker add-on, you can continue to do so for additional protection, or disable and remove the add-on and use basic adblock by itself for improved performance. Basic adblock is not enabled by default and is _not_ intended to comprehensively block all advertising content. [Read more about how TenFourFox basic adblock works.](https://tenfourfox.tenderapp.com/kb/general/using-the-tenfourfox-preference-pane)
* Re-tuned garbage and cycle collection intervals for improved performance ([issue 483](/classilla/tenfourfox/issues/483)).
* Additional DOM and JavaScript feature support ([issue 485](/classilla/tenfourfox/issues/485), [issue 488](/classilla/tenfourfox/issues/488)).
* Additional HTTPS/TLS cipher support ([issue 480](/classilla/tenfourfox/issues/480), [issue 489](/classilla/tenfourfox/issues/489)), improving connection security and fixing Amtrak and certain other sites.
* Multiple improvements to HTML, CSS, DOM and JavaScript standards compliance and performance ([issue 399](/classilla/tenfourfox/issues/399), [issue 482](/classilla/tenfourfox/issues/482), [issue 493](/classilla/tenfourfox/issues/493)).

## Fixed in this version of TenFourFox

* All relevant security and stability fixes from Firefox ESR 52.8.0 ([issue 491](/classilla/tenfourfox/issues/491)).
* A regression causing crashes in complex JavaScript sites has been repaired ([issue 495](/classilla/tenfourfox/issues/495)). This bug was first introduced in FPR6.
* A bug in DOM keyboard events support was repaired ([issue 497](/classilla/tenfourfox/issues/497)), restoring keypress detection for certain sites and JavaScript applications.
* Updated user agent strings for current versions of iOS, Firefox ESR and Android ([issue 492](/classilla/tenfourfox/issues/492)).
* Favicons from certain sites such as SourceForge no longer corrupt the Bookmarks and History menus ([issue 484](/classilla/tenfourfox/issues/484)). Note that these otherwise unrenderable icons now simply appear blank.
* Improved performance and additional fonts added to the ATSUI font blacklist ([issue 492](/classilla/tenfourfox/issues/492)), fixing Nerdwallet.
* RC4 ciphers and SPDY/3.1 are now officially deprecated and disabled by default, and they may be completely removed in a future version of the browser.

## Known issues specific to TenFourFox

If you don't see your problem here, [[please consult the FAQ|AAATheFAQ]] before [filing a report at Tenderapp](https://tenfourfox.tenderapp.com/):

* **Remember: Plugins do not work in TenFourFox and cannot be enabled.** [[Here is an explanation and suggested workarounds.|PluginsNoLongerSupported]]
* Starting in version 38, the new tab page is always blank for technical reasons.
* Starting in version 38, the default search provider is now Yahoo, not Google. You can change it back from the preferences page.
* 10.4Fx does not currently support WebGL, WebRTC, the Web Speech API or the webapp runtime, and scripts such as Arabic or Indic requiring glyph reordering or language-specific ligatures may not appear correctly without OpenType or Graphite fonts (see [issue 5](/classilla/tenfourfox/issues/5) for more information).
* TenFourFox intentionally uses a different chrome for windows and dialogue boxes than prior versions or the official Mac Firefox.
* Bitmap-only fonts (usually Type 1 PostScript) cannot be used by the 10.4Fx font renderer and are automatically ignored by the browser. A fallback font will be used in their place.
* Facebook "like" options may appear blank, even though they can still be clicked on and used. This is a technical issue that cannot be easily worked around ([issue 453](/classilla/tenfourfox/issues/453)).
* Personas and certain custom skins may hide the "traffic light" window buttons, but they are still present and will work if hovered over or clicked on ([issue 247](/classilla/tenfourfox/issues/247)).
* The "traffic light" buttons are misplaced on private browsing windows if the title bar is enabled (not the default). They function normally otherwise.
* Not all webcams are supported; in addition, multiple webcams may not all appear depending on how they are connected ([issue 221](/classilla/tenfourfox/issues/221)). [[Here is a list of supported webcam devices.|VideoDeviceSupport]]
* Printing may crash the browser on Mac OS X Tiger Server ([issue 279](/classilla/tenfourfox/issues/279)). Please note that Mac OS X Server is not supported currently.
* Crash reporting is intentionally disabled to avoid polluting Mozilla's crash tracking system with our reports. Please use your system's crash logs if you are reporting a reproducible crash. **Crashes that cannot be reproduced cannot be fixed, so please include detailed instructions on how to reliably trigger the crash with your report.**
* Although 10.4Fx will tell you when an update is available, you must download updates manually at this time. 

You are welcome to report other bugs that you find. However, please do not report Mozilla bugs to us. If the bug or crash occurs in both the current release of Mozilla Firefox (_3.6 doesn't count!_) and in 10.4Fx, this is a Mozilla bug, and you should file it at Bugzilla. **You must test your bug in both places -- bugs that are not confirmed to be part of 10.4Fx will be marked invalid so that we can keep our task list focused.** [Please report these issues to Tenderapp](https://tenfourfox.tenderapp.com) and an authorized volunteer reviewer will triage them for the worklist. _Do **not** file issues on Github_ unless you are an authorized contributor or have been specifically instructed to do so.