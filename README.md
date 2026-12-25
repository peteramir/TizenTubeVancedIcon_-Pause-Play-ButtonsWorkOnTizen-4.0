# ▶️ TizenTube ( with Vanced legacy icon )

<p align="center">
    <img width="600px" src=".github/assets/TizenTube Standalone Banner.png">
</p>

Download from [here](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/releases/download/fixes/TizenTube.wgt).

it can be installed besides the official TizenTube because it has a different package ID and a different icon.

[How to install .wgt file](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/How_to_install_wgt_file_to_Samsung_Smart_Tv.md).

This standalone version is based on TizenTube [v2.0.1](https://github.com/reisxd/TizenTube/releases/tag/v2.0.1)

The app loads my own [UserScript](https://cdn.jsdelivr.net/npm/@shadowtube/tizentube-noanimations/dist/userScript.js) from this link, which I maintain and keep updated.

I could fix "pause" and "play" buttons on Tizen 4.0 legacy TV with exact same remote in the attached photo ( the last row from the bottom ).
[See the Samsung TV remote layout](.github/assets/Samsung_TV_Remote.png)
**Note:** My Samsung TV model is: ua49n5300 49 inch ( this fork only tested on Tizen 4.0 )
## Reasons to install this fork

( can be installed beside the installed app since my fork have a different packageID + different icon )

I added these toggle options to [Reis's userScript.js](https://cdn.jsdelivr.net/npm/@foxreis/tizentube/dist/userScript.js):

### 1- Listing 3 videos in row for playlists.

<img src="https://raw.githubusercontent.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/main/.github/assets/listing_3_videos_in_row_for_playlists.jpg" alt="Listing 3 videos in a row for playlists">

### 2- When visiting a channel, only videos and playlists are displayed initially.

You can still scroll down and select "Videos" to access sorting options such as "Most popular", while keeping the 3-videos-per-row layout.

<img src="https://raw.githubusercontent.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/main/.github/assets/showing_only_videos_and_playlists_when_visiting_a_channel.jpg" alt="Showing only videos and
playlists when visiting a channel">

### 3- Seek with 1 tap

( seek 10+/10- without showing the annoying UI with just a single tap ).

**Notes:**
- Seeking with 1 tap doesn't work when the video is paused ( I made it intentionally to be able to navigate between ending cards but you need to pause the video first ).
- I didn't like to make "ok" button to pause the video because I used to using "pause" and "play" buttons on the remote.
- If you're changing video settings, such as quality or playback speed, while the video is playing, you can still use the Left/Right buttons on the remote to seek forward or backward by 10 seconds.
*Play the video with volume ON to listen the audio*

https://github.com/user-attachments/assets/a3bf2067-8bd1-46e4-ad58-1272920859b3

**Note:** This Video recorded on pc with [VaccumTube](https://github.com/shy1132/VacuumTube) and just used my [userScript](https://cdn.jsdelivr.net/npm/@shadowtube/tizentube-noanimations/dist/userScript.js) + used this small python code to show the buttons on the screen when I tap on it [here](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/tizen40_remote_overlay.py).
The same behaviour EXACTLY happends on Tizen 4.0 ( except that on Tizen 4.0 it doesn't need 2 clicks to open the video like the attached video ) | I used an open source screen recorder [ShareX](https://github.com/ShareX/ShareX) to record the video.

### 4- change youtube icon to youtube premium or remove youtube icon completely.

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/yt_premium_icon.jpg" alt="Youtube Premium icon">

### 5- change background color of "Home","Library" icons + remove its background-color.

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/sidebar_options_backgroundcolor.png" alt="Showing only videos and
playlists when visiting a channel">

### 6- Added refresh feed button

https://github.com/user-attachments/assets/573f9996-6547-4b88-9b5f-b60e29e2a1a0

**Note:** This Video recorded on pc with [VaccumTube](https://github.com/shy1132/VacuumTube) and just used my [userScript](https://cdn.jsdelivr.net/npm/@shadowtube/tizentube-noanimations/dist/userScript.js) + used this small python code to show the buttons on the screen when I tap on it [here](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/tizen40_remote_overlay.py).
The same behaviour EXACTLY happends on Tizen 4.0 | I used [ffmpeg command](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/ffmpeg_compression_command.txt) to compress the video to upload it + used an open source screen recorder [ShareX](https://github.com/ShareX/ShareX) to record the video.

### 7- Replace the English keyboard with QWERTY keyboard.

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/English_QWERTY_keyboard.png" alt="QWERTY English Keyboard">

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/Arabic_keyboard.png" alt="Arabic keyboard">

### 8- "Fix Subtitle Sync"

I added an option below "Turn off screen" option. It fixes subtitle synchronization issues by setting the subtitle container width to 66% of the TV screen.

**Notes:**

- This option affects the currently playing video and the next video only.
- Use this option only when experiencing subtitle synchronization issues, as not all videos have this problem.
<img src="https://raw.githubusercontent.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/main/.github/assets/fix_subtitle_sync_for_the_current_video.png" width="800" alt="Fix Subtitle Sync">
**Note:** *Subtitle sync* problem happends because v2.0.1 uses the official youtube app as a wrapper and just injects the user-scripts on it ; any part of the app which needs storage it can't write on the internal storage of the TV, it needs to be specified first in the user-script to be save in javascript localstorage. If you tried using v.2.0.1 without any user-script you won't be able change the language of the interface because it won't be able to write on the internal storage.
To solve this problem we need to use youtube.com/tv domain directly instead of depending on the official youtube app as a wrapper but this needs engineering and I can't do this step at the moment.
Enable only the first 4 options in "Fix UI" to not break subtitle sync in most videos.

### 9- change border color of focused video ( to be lighter to your eyes instead of using the solid white color ).

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/focused_video_border_color.png" alt="Change border color of focused video">

### 10- Remove the grey line which is on top of the thumbnail of playlist,mix videos.

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/remove_the_line_above_playlists_and_mix_videos.png" width="800" alt="Fix Subtitle Sync">

### 11- English & Arabic subtitle word-by-word.

I added two separate toggle options under **TizenTube Settings → Miscellaneous Settings**:

- English subtitle word-by-word.
- Arabic subtitle word-by-word.

This feature combines the correct text and spelling of the original subtitles with the individual word timestamps of YouTube's auto-generated subtitles, allowing words to appear progressively as the speaker pronounces them.
#### When enabled:
- A new word-by-word option appears above the original and auto-generated subtitles in the video's subtitles menu if both the original and auto-generated subtitles are available for the corresponding language.
- The word-by-word option is automatically selected by default when enabling subtitles on a supported video ( applies to both English and Arabic ).
- You can still manually select the original subtitles or auto-generated subtitles.
- Subtitles are displayed in a continuous rolling style without hiding and recreating the subtitle container whenever a sentence ends.

#### How does it work?

I implemented a custom **Sequence Alignment algorithm using Dynamic Programming, based on Levenshtein Distance (Edit Distance)**, specifically for this feature.

Instead of simply dividing the duration of a sentence by its number of words, the algorithm matches the words from both subtitle tracks and transfers YouTube's actual word-level timestamps from the auto-generated subtitles to the original subtitles.
The algorithm handles spelling differences, missing words, extra words, and differences in how words are split or combined.

For example, assume YouTube's auto-generated subtitles contain the following words and timestamps:

| Word | Timestamp |
| --- | --- |
| I | 0.1s |
| love | 0.3s |
| eye | 0.8s |
| phone | 1.0s |
| today | 1.7s |

After aligning them with the original subtitles, the result becomes:
| Word | Timestamp |
| --- | --- |
| I | 0.1s |
| love | 0.3s |
| **iPhone** | **≈ 0.8s** |
| today | 1.7s |

The algorithm identifies that "eye phone" corresponds to "iPhone" by analyzing the surrounding matching words, without needing to understand their meaning.

If a word is completely missing from the auto-generated subtitles, its timestamp is estimated between the nearest successfully matched words using **Timestamp Interpolation**.
This means that estimated timing is only used when necessary, rather than applying a fixed delay between every word throughout the video.

The algorithm also includes language-specific text normalization for Arabic and English to improve matching accuracy without modifying the original displayed text.

All processing is performed locally on the device without using external AI models, third-party APIs, or additional speech recognition services.

#### Known limitations / Downsides:

- Both original and auto-generated subtitles must be available in the corresponding language.
- The accuracy of this feature depends on how closely the original subtitles match the auto-generated subtitles.
- This feature works very well with English videos and many Arabic videos. However, I noticed that it doesn't work reliably with some Arabic tutorial videos because the auto-generated subtitles can be significantly different from the original Arabic subtitles.
- If the two subtitle tracks contain substantially different words or sentences, the algorithm may not be able to accurately align them, resulting in incorrect word timing.
This feature is not a new speech recognition system. It reuses YouTube's existing word-level timestamps and combines them with the correct text from the original subtitles.

https://github.com/user-attachments/assets/5c06c035-a02d-4aa0-ae3b-eae7e4725b6c

https://github.com/user-attachments/assets/54d68f77-ade2-4d71-87ad-0c52a7596750

I used [ffmpeg command](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/ffmpeg_compression_command.txt) to compress the video to upload it + used an open source screen recorder [ShareX](https://github.com/ShareX/ShareX) to record the video.

### 12- Disable Automatic Video Title Translation

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/Disable_Automatic_Video_Title_Translation.jpg" width="800" alt="Disable Automatic Video Title Translation">

### 13- Display Full Video Title.

<img src="https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/.github/assets/Display_Full_Video_Title.jpg" width="800" alt="Display Full Video Title">

### 14- Resume Video After Accidental Exit.

the timestamp stored in RAM when you tap on "Exit" button accidentaly in remote. no request sent.

https://github.com/user-attachments/assets/bd45afe5-6715-4e79-b18a-f2fd990e54fd

### 15- Frame-by-Frame Seeking While Paused.

*Note: this option Doesn't work on Tizen 4.0 , works only on VaccumTube⚠️*

https://github.com/user-attachments/assets/0fbd7666-69b7-4317-9ce9-a112516c14b6

### 16- "pause" + "play" buttons works on Tizen 4.0 legacy Remote.

you can see its code [here](https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/blob/main/standalone/service/patch.js)

### 17- Refresh page 'F5' ( press on it after making changes in toggle options ).

### 18- Restoring "Not interested" + "Don't recommend this channel" feature

Note: this feature is still being developing...⏳

### 19- Black Amoled theme.

**Credits:** [axotube](https://github.com/TizenDroid/axotube) | [userScript github](https://raw.githubusercontent.com/TizenDroid/axotube/refs/heads/main/dist/userScript.js) | [userScript cdn.jsdelivr](https://cdn.jsdelivr.net/gh/TizenDroid/axotube/dist/userScript.js).

### 20- Changed code of "Adblock".

~~**Credits:** [VacuumTube](https://github.com/shy1132/VacuumTube/blob/main/src/preload/modules/adblock.js).~~

**Credits:** [axotube](https://github.com/TizenDroid/axotube) | [userScript github](https://raw.githubusercontent.com/TizenDroid/axotube/refs/heads/main/dist/userScript.js) | [userScript cdn.jsdelivr](https://cdn.jsdelivr.net/gh/TizenDroid/axotube/dist/userScript.js). ( axotube code have a less buffering while seeking, enable all of its options except SSAI + disable my Adblock code ).

### 21- Black Amoled theme sidebar.

### 22- Modified SponsorBlock initialization to fix a memory leak.

I also adapted and improved parts of VacuumTube's SponsorBlock implementation to introduce the following three enhancements:

- **Persistent segment colors when seeking:** SponsorBlock segment colors remain visible on the progress bar while seeking. Additionally, when auto-skip is enabled for a specific category, the same segment is automatically skipped again if the user seeks back into it, without requiring confirmation.
  
- **Skip segments immediately upon seeking into them:** SponsorBlock detects when the playback position enters a segment's time range and skips it immediately, without requiring the user to play through the video normally to reach that segment.

  
- **Improved end-screen handling:** When SponsorBlock skips an "Ending/Credits" segment (or any segment located at the very end of a video), playback now automatically advances to the next video instead of restarting the current one. This is achieved by adjusting the segment's end time to leave the final second of the video unskipped, allowing YouTube's autoplay mechanism to trigger normally.
This adjustment only applies to segments at the end of the video; segments at the beginning or middle remain completely unaffected. Successfully implemented and tested on Tizen 4.0.

**Credits:** [VacuumTube](https://github.com/shy1132/VacuumTube/blob/main/src/preload/modules/sponsorblock.js) (original implementation adapted and improved).

### 23- Splitted "Fix UI" option to 6 options

( I recommend enabling only the first 4 options ) ( enabling "Fix UI" toggle option in [Reis's userScript](https://cdn.jsdelivr.net/npm/@foxreis/tizentube/dist/userScript.js) checks the first 5 options together ):

- Disable limited-memory mode.
- Full-animation app quality.
- Enable list animations.
- Enable long press.
- Remove app-quality class.
- Keep app-quality class.
  
### 24- Fix Long Press on Initial Home Feed

Experimental feature⚠️

it re-fetch the first home feed to make long press menu works on it ( because v2.0.1 executed the userscript.js after the page is loaded ; so long press button menu works on new fetched home feed ) ( still a demo feature ).

### 25- Hide: Super Thanks,join...etc

a toggle option to disable whatever you want from these optios:

- Super Thanks
- Join
- Ask
- Shop
- Comments
- Description
- Next
- Previous
  
### 26- Hide: feedback,stats for nerds

a toggle option to disable whatever you want from these optios:

- Report
- Feedback
- Stats for nerds

### 27- Jump between Chapters using CH+/CH- + show chapter sections in the progress bar like Youtube Desktop

Credits: [axotube](https://github.com/TizenDroid/axotube)

Note: it doesn't work on my v2.0.1 fork ⚠️ , it only works on [axotube](https://github.com/TizenDroid/axotube) architecture because it uses a local files inside the build .wgt file , I still didn't move completely to it.

## ⚠️ Disclaimer

**This is an independent, community-developed project and is not affiliated with, endorsed by, or officially associated with Samsung, Tizen, or YouTube.**

## Feedback

Send me a message on my [Telegram](https://t.me/username309x) and tell me if it helped you with your own Tizen 4.0.
## Building from Source

You should always clone from the latest release tag, since latest commit may contain incomplete features and bugs.

Builds will be created in the standalone/releases/ folder.

```sh
git clone https://github.com/peteramir/TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0/tree/main
cd TizenTubeVancedIcon_-Pause-Play-ButtonsWorkOnTizen-4.0

# The DIAL server (built to the project root at dist/service.js).
cd service
npm install
npx rollup -c rollup.config.js
# standalone/service (it will automatically locate and copy `service.js` from above, and it will also copy our new `patch.js`).
cd ../standalone/service
npm install
npm install -g @vercel/ncc https://github.com/reisxd/tizen.js/tarball/main
npm run build
# To make your own .wgt release ( note: Aa111111 is the password of my cert created by TizenStudio 'didn't upload it on the repo' , search if you can to make an unsigned .wgt file to install it later with [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases) ( to not need to install the whole TizenStudio just to make a .wgt unsigned release ) ( change the path of "tizenjs build" line to your .p12 certificate file ).
cd standalone
mkdir release
tizenjs build . -t wgt -o release/TizenTube_userScript.wgt --author F:\PETER\TizenBrew\Tizen_Certificate\myprofile9/author.p12 --authorPwd Aa111111 -p public --ignore node_modules,/.*\.wgt$/,/userwidget/,/release/
```

## Credits

Forks I appreciate its work: [axotube](https://github.com/TizenDroid/axotube) | [KrX3D](https://github.com/KrX3D/TizenTube).

A special thank to [VaccumTube](https://github.com/shy1132/VacuumTube) which without it I couldn't develop any of these new features. I depended totally on its DevTools and its console tab to test javascript code before moving it to TV.

Special thanks to [Reis](https://github.com/reisxd/TizenTube), the original author of TizenTube, for building the core project.

## My other repos

I brought three of my TizenTube features to YouTube Desktop. Each is available as a userscript or a Chrome extension.

- [**YouTube Desktop Original Video Titles**](https://github.com/peteramir/YouTube-Desktop-Original-Video-Titles) — See original video titles on the Home feed and in search results.
  
- [**YouTube Desktop Word by Word Subtitles**](https://github.com/peteramir/YouTube-Desktop-Word-by-Word-Subtitles) — Follow English or Arabic subtitles word by word, with text from manual captions and timing from auto-generated captions.

  
- [**YouTube Desktop Premium Logo**](https://github.com/peteramir/YouTube-Desktop-Premium-Logo) — Give the desktop header a Premium-style logo that adapts to light and dark themes.
