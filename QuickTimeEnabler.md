_The QuickTime Enabler is deprecated but still supported. However, **there will be no future versions of the QTE.** If you are looking for a way to play H.264 and MPEG-4 video in TenFourFox, we recommend [[the MP4 Enabler|PlayingH.264]] instead._

# Using the TenFourFox QuickTime Enabler

The TenFourFox QuickTime Enabler (hereafter the QTE) allows you to play selected HTML5 video and audio files and YouTube videos in QuickTime, outside of the browser. You can even play H.264 content with the QTE. This gives you a safer alternative to Flash for many videos.

For security considerations with QuickTime 7, [see this blog post](https://tenfourfox.blogspot.com/2012/05/security-blanket-blues.html).

The QTE does _not_ play Flash applets, and is not a substitute for Flash. Sites that only allow video playback through Flash are not compatible with the QTE. In addition, sites that use TLS 1.1 encryption or later **will not work** with the QTE.

## Installing the QTE

The QTE is an optional add-on for 10.4Fx. It is not part of the browser by default; you must download it separately. The most recent version is always available from this page.

The QTE requires QuickTime 7. It may not work properly with QuickTime X if you are using an Intel system (which is, of course, not supported anyway).

Once downloaded, drop it on the TenFourFox window, approve the installation and follow the prompts. You do not need to restart the browser; the add-on takes effect immediately.

### Additional codecs required

The video formats you can play are significantly increased by installing [Perian for QuickTime](http://www.perian.org/) and it is strongly recommended. Follow the installation directions.

For Tiger users, some H.264 videos may require additional H.264 profile codec support, which the `avc1Decoder` package offers. Although this package is no longer supported by its author, [you can download a copy from our SourceForge repository](http://sourceforge.net/projects/tenfourfox/files/addons/qte/codecs/avc1Decoder.dmg/download). Install the component in `/Library/QuickTime` and, optionally, install the preference pane.

Restart QuickTime Player after installing any new components. However, you should not need to restart your Macintosh.

## Using the QTE

When you open a video with the QTE, QuickTime Player will automatically start and the video will open outside of the browser. You can have as many videos open as you like. For best results, make sure `Automatically play movies when opened` is checked in Preferences in the QuickTime Player. Once the video has sufficiently buffered, it will automatically begin to play.

### To play YouTube videos

If you are on a page at `youtube.com`, simply right-click anywhere on the page. A context menu will appear with a list of resolutions. Click on the desired resolution; if it is available, it will be loaded, and if it is not the QTE will select a fallback resolution. Even if the video states it is "unavailable," you may still be able to access the video with the QTE.

The QTE will tell you the source URL, and then the video will load in QuickTime Player.

If you are using a G5 or dual-processor G4 at or above 1.25GHz, you can probably play most 720p high definition videos. Only G5s at or above 2.5GHz can play 1080p video satisfactorily, and for best results you should set Performance to Fastest in System Preferences. Slower dual-processor G4, single-processor G4 and G3 systems should use standard 480p definition only.

If you are using HTML5 WebM video, you may need to stop the video from playing in the browser or close the video tab entirely before opening it in the QTE.

If you are trying to play an embedded YouTube video, you may be able to SHIFT-right-click (hold down SHIFT and right-click) on the video to play it, but this will not work if the site has only embedded the Flash video stream. If the site has a link to the actual YouTube video page, this will be more reliable.

If you have QuickTime Pro, you can then save the video to disk to play later.

### To play generic HTML5 video and audio

Sites that use the `<video>` and `<audio>` tags can play directly in the QTE. Simply right-click on the video or audio and select `Open Media in QuickTime`. The QTE will tell you the source URL, and then the media will open in QuickTime Player.

On some sites, you may need to click the video to start it playing before the browser will let you select the Open Media option.

If you have QuickTime Pro, you can then save the media file to disk to play later.

### To play links to video and audio

If you are on a page where you have a link to an audio or video file, you can right click on the link and select `Open Link in QuickTime`. The QTE will then get the target of the link, tell you the source URL it found, and then try to play it in QuickTime Player.

There is no way the QTE can know what's on the other end, however, so use it only on links you reasonably believe are playable media files. For example, links and buttons that run JavaScript instead of going to a media resource won't work with this.

If you have QuickTime Pro, you can then save the media file to disk to play later.

### To load images into QuickTime Player

The QTE can also load images into QuickTime Player. The image does not have to be animated. Simply right-click on the image and select `Open Media in QuickTime`. The QTE will tell you the source URL, and then the image will open in QuickTime Player.

If you have QuickTime Pro, you can then save the image to disk to view later.

### Sites that _do not work_ with the QTE

Sites that only offer an encrypted version of their site _will not work_ if the site uses TLS 1.1 or later.

Sites that only offer video through Flash _will not work_ (example: CNN, Fox News), unless they offer an HTML5 option.

Sites that require a username and password _will not work_ (example: Vimeo).

YouTube videos that require displaying advertisements _will not work_.

For these sites, one of the Firefox video downloader add-ons may allow you to still retrieve and view these videos outside of the browser.

## Download the QTE

**For 24.x, 31.x and 38.x:** [The most current version is v.120, downloadable here](https://sourceforge.net/projects/tenfourfox/files/addons/qte/qte-v120.xpi/download).

### Changelog

v.120. 24 only. Fixes jetpack version. Minor bug fixes.

v.116. 17 only. Fixes jetpack version.

v.115. Fixes YouTube playback; adds play-from-link support. Last version to support TenFourFox 10.

v.114. Converted to beta. 