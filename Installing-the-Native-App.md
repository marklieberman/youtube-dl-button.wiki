## Windows

1. Obtain a copy of [youtube-dl and the Microsoft redistributable](https://ytdl-org.github.io/youtube-dl/download.html) and install it.

1. Save youtube-dl.exe in `C:\Users\**username**\AppData\Local`. Double click on youtube-dl.exe and ensure that it runs. Windows SmartScreen will often prevent it from running the first time.

1. [Download a copy of ffmpeg.exe](https://ffmpeg.org/download.html) and save it to `C:\Users\**username**\AppData\Local\ffmpeg.exe`.

1. [Download a copy of deno.exe](https://github.com/yt-dlp/yt-dlp/issues/14404) and save it to `C:\Users\**username**\AppData\Local\deno.exe`.

1. Download the native app from the releases tab on the GitHub repository, or checkout and compile the native-app using Visual Studio. I leave the compiled YoutubeDlButton.exe in the bin/Releases folder but you may move it elsewhere according to your preference.

### Firefox

1. Create a native application manifest so that Firefox can locate YoutubeDlButton.exe. Using a text editor, copy the following into `C:\Users\**username**\AppData\Local\youtube-dl-button-manifest.json` and edit the path property accordingly.
    ```json
    {
      "name": "youtube_dl_button",
      "description": "Companion application for youtube-dl-button extension.",
      "path": "Absolute path to YoutubeDlButton.exe goes here. (e.g.: C:\\youtube-dl-button\\native-app\\bin\\Release\\YoutubeDlButton.exe)",
      "type": "stdio",
      "allowed_extensions": [ 
        "youtube-dl-button@liebs.ca" 
      ]
    }
    ```

1. Add a registry entry so that Firefox/Edge can locate the manifest. In an elevated command prompt, run:
    ```cmd
    reg add "HKEY_CURRENT_USER\SOFTWARE\Mozilla\NativeMessagingHosts\youtube_dl_button" /ve /d "C:\Users\**username**\AppData\Local\youtube-dl-button-manifest.json" /f
    ```

1. Install the youtube-dl-button extension for Firefox. (Open about:addons and use the gear menu to select "Install from file...") After installation, configure the path to youtube-dl.exe and your downloads folder in the add-on options for Youtube-DL-Button.

### Chrome and Edge

1. Create a native application manifest so that Edge can locate YoutubeDlButton.exe. Using a text editor, copy the following into `C:\Users\**username**\AppData\Local\youtube-dl-button-manifest.json` and edit the path property accordingly.
    ```json
    {
      "name": "youtube_dl_button",
      "description": "Companion application for youtube-dl-button extension.",
      "path": "Absolute path to YoutubeDlButton.exe goes here. (e.g.: C:\\youtube-dl-button\\native-app\\bin\\Release\\YoutubeDlButton.exe)",
      "type": "stdio",
      "allowed_origins": [
        "chrome-extension://emnbddjkbcgljgpngnbhgdchlakhpgpn/"
      ]
    }
    ```
 
1. Add a registry entry so that Firefox/Edge can locate the manifest. In an elevated command prompt, run:
    ```cmd
    reg add "HKEY_CURRENT_USER\SOFTWARE\Microsoft\Edge\NativeMessagingHosts\youtube_dl_button" /ve /d "C:\Users\**username**\AppData\Local\youtube-dl-button-manifest.json" /f
    ```

1. Install the youtube-dl-button extension for Firefox. (Open about:addons and use the gear menu to select "Install from file...") After installation, configure the path to youtube-dl.exe and your downloads folder in the add-on options for Youtube-DL-Button.
