# Video DownloadHelper does not seem to work on site XXXX, what to do ?

There is probably nothing we can do right now to make VDH work on this site, but having data about this issue is very important to us in order to make Video DownloadHelper improve in the next version.

Please go to [the support forum](https://github.com/aclap-dev/video-downloadhelper/discussions/categories/help-and-q-a) and search for about topics related to the site domain you have problem with. If you can't find any, create a new topic, providing a link to at least a video page and the description of the issue you are experiencing.

# Why are downloaded videos shaking when played on QuickTime/Mac ?

You are on a Mac and you watch a HLS or DASH video with QuickTime.

This is a known issue. Being premium, there is no watermark in the generated video, so the aggregation does not re-encode the video stream. This is much faster but it turns out QuickTime does not like it.

There are 2 known workarounds:
* use another video player than QuickTime, for instance VLC from https://videolan.org/
* re-encode the downloaded video (you can do download+conversion in a single operation) to output format "Re-encoded MP4 (h264+aac)" which ensures the video is re-encoded

[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/cxBm8mwSnOM/u7o_ZQD2CAAJ)

# On a specific site, the downloaded file has no audio (or only audio and no video) ?

It could be 2 things: either this is an issue with your local audio/video player, or Video DownloadHelper really only downloaded the audio or video part of the media.

In the first case, make sure the audio is turned on by playing any other video or song you have on your computer. If it's not the problem, it is possible that your player miss the appropriate codecs (the software drivers to handle specific audio/video encoding). We recommend giving a try using [VLC video player](https://videolan.org/), a high quality free video player.

If the former did not work for you, then there is a good chance Video DownloadHelper did not downloaded the media properly. Nowadays, it is very common for web sites to stream separately audio and video, with a web page player resynchronizing both channels. Video DownloadHelper tries to accomodate standard methods for aggregating audio and video, like in HLS or DASH protocols, but sometimes, the web site used a homemade method and our extension has no clue on how to reunite both streams. In this case, sorry but we should consider Video DownloadHelper just does not work for this site.

[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/iJhs2hDeatA/iZFflLuhAgAJ)

# The download aborted and I am left with a .part file. Can I recover the media file from it ?

Unfortunately no, sorry. The temporary .part file contains the audio/video raw data but it misses synchronization data required to make use of the raw data. Those meta data are kept in memory and if the download has aborted or the browser restarted, they are lost and there is no way to recover them apart from restarting the download from the beginning.

[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/gqA7CuoKH3k/_QmYQptMFQAJ)

# Why don't I see the Video DownloadHelper 3 balls icon in the toolbar ?

If Video DownloadHelper is installed, the icon may just have been hidden from the toolbar. Just [pin it](Lost-icon).

In other cases, first make sure, Video DownloadHelper is really installed in your browser. On Firefox, click the 3-stripes icon at the top right then click Add-ons, on Chrome, click the 3-dots icon at the top right then click More Tools > Extensions. If you cannot see the extension, [(re)install it](https://github.com/aclap-dev/video-downloadhelper/wiki#1-the-extension)

If you are on Chrome, in an incognito window, you need to perform a specific action once to make the extension available: click the 3-dots icon at the top right then click More Tools > Extensions, pick Video DownloadHelper and tick checkbox Allow in incognito.

If the former did not help, please check the [support forum](https://github.com/aclap-dev/video-downloadhelper/discussions/categories/help-and-q-a)

# I have a Video DownloadHelper for Firefox license, how can i use it on Chrome or Edge ?

Sorry you cannot. Licenses are specific to browsers: Firefox, Chrome and Edge and cannot be used interchangeably.

# I have a Video DownloadHelper for Chrome license, how can i use it on Firefox or Edge ?

Sorry you cannot. Licenses are specific to browsers: Firefox, Chrome and Edge and cannot be used interchangeably.

# I have a Video DownloadHelper for Edge license, how can i use it on Chrome or Firefox ?

Sorry you cannot. Licenses are specific to browsers: Firefox, Chrome and Edge and cannot be used interchangeably.

# Why doesn't Video DownloadHelper for Chrome allow downloading videos from YouTube ?

Google does not allow Chrome extensions to download videos from YouTube. If we made Video DownloadHelper for Chrome download YouTube videos, our extension would be taken out of the Chrome WebStore.

To download Videos from YouTube, you should consider installing [Firefox](https://getfirefox.com/) then [Video DownloadHelper for Firefox](https://addons.mozilla.org/firefox/addon/video-downloadhelper/).

[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/Gw1K5K5eUqs/_5VdsESYBgAJ)

# I Lost my license how i can get it back ?

For EVERYONE who lost their license key:

License keys are relevant on the Firefox, Edge and Chrome versions. Check[ https://www.downloadhelper.net/recover-license](https://www.downloadhelper.net/recover-license) to get your license key to be mailed back to you.

Please note that licenses for Chrome, Firefox and Edge cannot be used interchangeably. In other words, a VDH/Chrome license won't work on VDH/Firefox nor VDH/Edge and the other way around.

For any othe question about licenses please use our [dedicated forum](https://github.com/aclap-dev/video-downloadhelper/discussions/categories/license-purchase-requests).

[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/RtbjHuw2kM0/HLqSGGEZCQAJ)

# Can i use paypal to purchase a license ?

Paypal have been very unprofessional with us as they will probably be with you at some point, blocking all your money without giving you any reason nor any way to ask. We strongly advise not to work with them.

So, no, you cannot use paypal to purchase a Video DownloadHelper license nor make a donation.


[Go to discussion](https://groups.google.com/d/msg/video-downloadhelper-q-and-a/4YCHyka4BMs/SS1q-V1wBwAJ)

# I cannot find an answer to my question in this FAQ. What do i do ?

Go to [Video DownloadHelper support forum](https://github.com/aclap-dev/video-downloadhelper/discussions/categories/help-and-q-a) and make searches from there. If you cannot find an answer, please feel free to create a new topic and provide appropriate details about your issue.