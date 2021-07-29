### Getting Started

This addon requires a native client application to be installed. The native client is responsible for managing communication between youtube-dl and the browser. After you install the native client, be sure to configure the path to youtube-dl in the addon options.

### Popup Guide

<img src="images/popup-tab-saving.png" height="400"/>

1. __Grab Buttons__: The first button sends the URL to youtube-dl. The second does the same, but overrides the format to "bestaudio" to easily download music.

2. __Save In__: The location in which the video is saved. Uses the default value from the addon options when empty. Value is saved per-domain.

3. __Job List__: The list of jobs sent to youtube-dl. The latest line of output from youtube-dl is displayed. Click the eye icon to view the complete output.

4. __Self-update__: Asks youtube-dl.exe to perform a self-update to the latest version.

5. __Clear Job List__: Removes all completed jobs from the job list.

<img src="images/popup-tab-switches.png" height="400"/>

6. __Format Selection__: The video format to download. Uses the default value from the addon options when empty. Value is saved per-domain.

7. __Output Template__: The template for the filename of the saved video. Uses the default value from the addon options when empty. Value is saved per-domain.