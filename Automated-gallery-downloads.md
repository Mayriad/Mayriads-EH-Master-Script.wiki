## Table of contents

- [Introduction](#introduction)
- [Setup](#setup)
- [Gallery download](#gallery-download)
- [Page download](#page-download)
- [Torrent download](#torrent-download)
- [Doggie bag archive download](#doggie-bag-archive-download)
- [H@H archive download](#hh-archive-download)
- [Issues](#issues)
- [Credits](#credits)

## Introduction

The automated gallery downloads feature automates gallery downloads using the three official gallery download methods, which include the doggie bag archiver, H@H downloader, and EHTracker torrents. It also includes a page download button that will automatically start downloads to download all galleries on one page or all pages after it is clicked.

This is not an image crawler, so you need to be logged in and GP or credits will be required to download galleries, unless you only download torrents. Furthermore, the site only allows you to use the H@H downloader if you are running a H@H client. The upside is that this may well be the easiest and fastest option for mass downloads, and it is unlikely that you will get banned for using this script, unless your setting for the page download mode is [too aggressive](#page-download).

This feature was previously extracted from a very old version of this master script to make a separate userscript for an emergency release in July 2019, which was called Mayriad's EH Download Shortcuts. If you are still using that old script, you should remove it and install this master script instead, because that old script is vastly inferior to the overhauled version of this feature in the current master script.

Lastly, as I stated in the readme on the face of this repository:

> 4. Although I have been using it for years, this script is way too big (25+ features and 5000+ lines of code) for me to test thoroughly all usage scenarios on all platforms, browsers, userscript engines and EH pages for this public release. This is made slightly worse by the fact that I have rewritten this script over the last 4 months and also added new features. Furthermore, there are errors that the script cannot handle, because I cannot trigger and test them in the first place. Therefore, there might be bugs and you should submit a report to me if you ever encounter one.

Although I have not had any problem downloading galleries with the current version of this feature, I do not know whether it will also work perfectly for you. For the time being, please be careful with this feature and check the actual files you downloaded for missed downloads and duplicates; simply counting the numbers should be good enough.

[⇧ Back to table of contents](#table-of-contents)

## Setup

If you want to use this feature, you basically have to use Tampermonkey, because `GM.download()` is needed to safely download doggie bag archives and torrents, and only Tampermonkey supports this function nicely. Then, you will need to grant one or two additional permissions to this script in Tampermonkey following the instructions below.

On the other hand, if you are not planning to download doggie bag archives or safely download torrents using this feature, this feature can still download archives using the H@H options if you qualify for the H@H downloader, and torrents using the less reliable iframe method. In this case, you need to adjust the first option below accordingly and untick the second option. You can also use userscript engines other than Tampermonkey, although I cannot recommend this route since I have not deeply tested this script on other engines.

If you enable at least one of the options below on a Chromium browser, you firstly need to head to the "downloads beta" section in Tampermonkey advanced settings, change download mode to "browser API" and agree to let Tampermonkey handle your downloads. The advanced settings are only available if you enable the advanced config mode in your Tampermonkey settings, which should be the first option on top. This step is required to use `GM.download()` to safely handle your downloads. Some non-Chromium browsers may require this step as well.

If you enable at least one of the options below on Firefox, you should be aware of a bug with GM.download(). When you download a file with a filename that is too long to be saved, the gallery download button will stay in the yellow "downloading" state, but the actual download will directly fail. This happens because GM.download() does not automatically format filenames on Firefox while it does do this on Chromium browsers. This is beyond my control and cannot be fixed anytime soon. I have thought about it but there does not seem to be a good solution to this like a magical filename length limit and you will have to live with it if you have to use this feature on Firefox. Fortunately, I think files with such long filenames will not show up very often, and stuck downloads are fairly easy to detect and manually download.

In any case, you need to allow your browser to download multiple files on EH. To ensure the best download experience, you should also configure your browser to automatically save files without promoting you to select a download location for each file.

### Option to download non-H@H archive types

Selecting a non-H@H archive type for this archive download option in the control panel

```
☑ Download this type of archive when torrent download is disabled above or unavailable:
```

requires giving this script cross-origin access to all domains at all times, because EH serves archive downloads from unknown, random IP addresses instead of fixed domain names. This cannot be avoided as long as Tenboro does not change how archives are served.

When you use this feature to download an archive without doing the steps above first, a page that says "a userscript wants to access a cross-origin resource" will show up to warn you, and you can click "always allow all domains" to grant this permission.

Alternatively, to manually grant this permission, you can open this script in your userscript engine, go to the settings tab for this script, then add "*" (without quotes) to the "user domain whitelist" under "XHR security".

### Option to use GM.download() for torrents

This option in the control panel

```
☑ Use the more reliable GM.download() method to download torrents
```

requires adding ".torrent" (without quotes) to the "whitelisted file extensions" under "downloads beta" in the Tampermonkey advanced settings mentioned above, because ".torrent" is not a common extension and is not whitelisted by default in Tampermonkey.

[⇧ Back to table of contents](#table-of-contents)

## Gallery download

When you have at least enabled one of the three gallery download methods in the control panel, this feature will place single gallery download buttons on top of the category buttons in a gallery list. If you have only enabled torrent download, then the galleries that do not have a torrent will not have these buttons added.

### Button states

These buttons will only show when you hover your mouse pointer over the category buttons, so that they will not block the category information from view. The colour of each button and the displayed text on it show the status of each gallery download:

- A blue button that says "download" means a gallery download has not been started.
- A yellow button that says "loading" means a gallery download is automating the steps before the file download.
- A yellow button that says "downloading" means a archive or torrent file is downloading in your browser.
- A black button that says "done" means the download has successfully completed, and you should be able to find the downloaded file, or a download instruction in your H@H client.
- A red button that says "unavailable" means the download has failed because it encountered a problem, which is expected to go away in a few hours.
- A red button that says "failed" means the download has failed because it encountered a deeper problem, which will not solve itself anytime soon. This could be a problem with the specific gallery, a problem in the way you setup and use this feature, or [an error that cannot be handled by this feature yet](#issues).

Note that this script does not permanently record the state of each gallery download, so the states above will be reset if you leave or refresh the gallery list page.

### Work flow

The first three states in the list above are sequential, while the last three are mutually exclusive end states after the first three states:

1) Clicking a blue download button will change it to the yellow "loading" state and the script will start the download process in the background.

2) Then, it will automatically move to the yellow "downloading" state if a file download has been successfully started in your browser using a secure method, which means this state will be skipped for torrent downloads if you have not enabled the [option to use the more reliable method](#option-to-use-GMdownload-for-torrents). This state will also be skipped for H@H downloads, because the H@H download options do not start file downloads in your browser.

3) While the button is in the yellow states, you can click this gallery download button to cancel the download. You can also cancel the file download in your browser's download manager during the "downloading" state. In both cases, the button will revert back to the initial blue state, where you can click the button to start the download again.

4A) If the download process encounters no problem and finishes successfully, the button will move to the black "done" state.

4B) On the other hand, if a problem was indeed encountered during the yellow states, the button will move to one of the red states depending on the type of problem encountered. A notification will pop up to tell you exactly what error was encountered and what you should do, and a tooltip will be added to the button so that you can read it again. In these red states, you can retry the download by clicking the button, although it will just fail again if the problem is not solved.

[⇧ Back to table of contents](#table-of-contents)

## Page download

Enabling the option for the page download button in the control panel will add this button next to the control panel button, and it will be available on all types of gallery lists. Clicking this button will start the page download mode, in which the master script will automatically start gallery downloads until all galleries on the gallery list page have been attempted, which means every gallery has either been downloaded or failed to download. Clicking this button again while the page download mode is running will stop this mode, but files that are being downloaded are allowed to finish.

This mode will keep the number of concurrent downloads to the number you set in this option, which defaults to 3. You can increase this number above 3 if you are downloading doggie bag archives, but a high number like 9 might lead to temporary bans due to excessive page loads; if you are not downloading doggie bag archives at all in the page download mode, the gallery downloads will load very quickly and you should probably lower this number to 1 to be safe.

As this option says in the control panel, this number is per tab, so it applies to each gallery list page, and you can still exceed this number if you download multiple pages in multiple tabs. Essentially, this page download mode just clicks the gallery download buttons for you while watching this concurrent download limit.

### End states

This mode will ignore galleries that are already in the three end states, "unavailable", "failed" and "done", when this mode gets to them, so failed and completed galleries will not be automatically tried again in this mode, although you can still manually retry the failed downloads by clicking these red buttons. If there is ever a need again, I can add back an option to automatically retry downloads in the "unavailable" state. Furthermore, if a button becomes "failed" due to a script setup problem while the page download mode is running, this mode will stopped because further downloads will fail from this incorrect setup as well.

While this button is enabled, the text on this button will show the number of failed downloads after all galleries on a page have been attempted, regardless of whether they were attempted automatically by the page download mode, or manually by clicking the individual gallery download buttons. If there are no failed downloads at all, this button will say "page downloaded" instead.

### Page range download

One of the child options for this page download mode in the control panel extends this mode to a page range. This option

```
☑ Automatically start downloading the next page after a page has been fully downloaded in this page download mode, so that all pages can be download in one click
```

allows the page download mode to be continued on the next page after the current page is finished, so enabling this child option allows this mode to download galleries recursively on all pages from the current gallery list page onwards.

With this enabled, the page download mode will only stop when it has reached the last gallery on the last visible page in a search result. This means it will not wrap around after the last page to check the first page; therefore, if you start this mode on a page in the middle of a full page range, you will miss the galleries on the pages before it. Also, maybe you need to be careful not to mis-click the page download button with this child option on, and leave the tab open, because you may end up accidentally downloading a lot of galleries; for instance, if this happens on the front page, this mode will attempt to download the entire EH, which is theoretically possible.

[⇧ Back to table of contents](#table-of-contents)

## Torrent download

How this feature selects and downloads torrents depends on whether you have enabled the archive download option, and this torrent requirements child option in the control panel:

```
☑ Only prioritise it when the gallery has an up-to-date torrent with at least X seeds, but ignore this and download any torrent when the gallery is larger than Y MB, or if archive download is disabled
```

**In the scenario where these options are both enabled:**

1) When this feature is attempting to download a gallery with torrents, it will firstly ignore the outdated torrents that are not up-to-date compared to the gallery, and the unseeded ones that have zero seed. These two requirements are fundamental and always checked in this scenario.

2) If no torrent meets these requirements, torrent download will not be prioritised, so an archive will be downloaded instead. Otherwise, it will continue to check the size of the largest torrent among the up-to-date and seeded torrents, and use it as a proxy for the size of this gallery.

3) If its size is greater than `Y` MB in the child option above, this gallery will be deemed too large for archive download, so this largest torrent will be downloaded without applying the `X` seeds requirement above.

4) Otherwise, if the size is below `Y` MB, this feature will continue to the next step to find torrents that meet the minimum seeding requirement of `X` seeds.

5) If no torrent meets this last requirement, torrent download will not be prioritised, so an archive will be downloaded instead. Otherwise, the largest torrent among the torrents that pass all requirements will be downloaded.

Overall, in this scenario, this feature will definitely avoid outdated and unseeded torrents, and then it will avoid downloading archives that are unacceptably large and torrents that are unacceptably under-seeded. The largest torrent is downloaded because it is probably the best torrent among the ones that meet the requirements.

In case it is not clear to you, decreasing `X` will allow you to avoid more archives and download more torrents instead, but these torrent downloads are less likely to finish in your torrent client, while decreasing `Y` will allow you to avoid more archives that you are too large and costly for you. 

**In the scenario where these options are not both enabled:**

When this feature is downloading a gallery with torrents, it will just directly download the most seeded torrent for that gallery without checking any requirements at all.

In this scenario, this feature just ensures a torrent will be downloaded if a gallery has one, and it will choose the most seeded one to have better chance at actually finishing the download in your torrent client. Also, if the archive download option is disabled, automated gallery download will not be available for galleries that do not have torrents, so these galleries will not have the individual gallery download buttons.

[⇧ Back to table of contents](#table-of-contents)

## Doggie bag archive download

This is the universal download method that is applicable to every gallery. You can choose between the original archive and the resample archive, but only the original archive is always available. As a result, even if you have selected to download the resample archive, this feature will still download the original when the resample is not available.

When you are downloading a doggie bag archive, it is possible for the gallery download button to stay in the yellow "loading" state for several minutes, because the archive can take time to create and this depends on the site and not this script. This usually happens on old, large galleries. These galleries do not have archives ready for download because they are old, and recreating the archives take time because the galleries are large. It is not right if the button stays "loading" for ten minutes, though.

If you enable the option to append identifiers to archives downloaded by this feature, you can easily add metadata to these archives in LANraragi using the dedicated LANraragi metadata plugin for this script. Please read [its feature description](https://github.com/Mayriad/Mayriads-EH-Master-Script/wiki/Feature-descriptions#lanraragi-metadata-plugin) to learn the details. Note that this option cannot work on some browsers, because they do not respect the filename specified in userscripts. It should at least work on Firefox, while some or most Chromium browsers will not support it; the only Chromium-based browser I know that seems to support this option is the Chromium-based Microsoft Edge.

## H@H archive download

You can select one of the six H@H archive types in the archive download option in the control panel to use the H@H downloader, provided that you qualify for it. In this case, this feature will not download anything in your browser, and it basically just completes the clicking process for you. Similar to the doggie bag archive method, H@H is also universally applicable and only the original version is always available. Therefore, this feature will download the original when the resample resolution you have chosen is not available.

This is feature is relatively new and might be buggy, because I do not have access to the H@H downloader and could only add support for this download method with [external help](#credits) after receiving feature requests for it. Since I wrote this feature blindly and also cannot test it myself, it had a few significant problems a while ago; I have not received any bug report about it recently, but I have just rewritten this whole feature, so it is still possible for you to have problems with this method.

Unlike the doggie bag archives, H@H downloads do not stay free for a week after they are bought, so a bug in the code for this method can lead to retries that can cost you a lot of GP. Therefore, for the time being, you need to be careful when you set this feature to download a H@H archive type. You can try it first and watch your GP wallet and H@H status before you start downloading a lot stuff using the H@H downloader via this feature. If you see weird behaviours like a button stuck in the yellow "loading" state for ten minutes, you should stop the page download mode if it is running, and click the gallery download button(s) to cancel the download attempt(s).

[⇧ Back to table of contents](#table-of-contents)

## Issues

Most users who have problems with this feature simply did not complete the setup according to the instructions, so please firstly confirm that you have completed the simple setup process.

This script definitely cannot handle all errors that may occur when you use this feature, because there are some errors that I cannot trigger, which means I cannot add code to handle them. Therefore, please submit a report and discuss with me if this feature does not work for you. I think the most important error that cannot be handled right now is the error that would happen when you download doggie bag archives with this feature without enough GP or credits.

A known, non-technical problem is that the page download mode can create duplicate downloads on gallery lists that change quickly, because the last a few galleries on the last page downloaded may become the first a few galleries on the next page to be downloaded when you advance to this next page. This feature cannot keep permanent download records for various reasons, so this problem cannot be automatically avoided. However, this should not be a significant problem in practice, unless you are downloading the entire EH starting from the front page or by tag, or downloading your favorite list while adding more favorites.

[⇧ Back to table of contents](#table-of-contents)

## Credits

EH member Spdu - For supplying reference material for the H@H archive download method and later testing it, because I do not have access to the H@H downloader myself.

[⇧ Back to table of contents](#table-of-contents)