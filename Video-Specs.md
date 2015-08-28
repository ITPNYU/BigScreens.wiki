## Rendering for OF
* Download the [AfterEffects templates](https://www.dropbox.com/sh/z3gwp252bfqa2ak/AAD_UTx9gcaXOu7A4RQTOxwDa?dl=0)
* Resolution **11520x1080** pixels (remember only the top **973** pixels will be visible)
   * Each movie will be **3840x1080** pixels
* We think exporting with **PHOTO-JPG codec** works best.
* However, playback can be choppy therefore, try 1/2 or 2/3rds resolution.
* If it's still choppy, try limiting the bitrate to 24000 kpbs
* Make sure your audio track is in the file for the middle computer.
* **IMPORTANT** Render a 10 second clip for testing before rendering your whole timeline

## Watchout Settings
* [Download the AfterEffects templates](https://www.dropbox.com/home/Utils/utils/AE/watchout)
* Resolution: **14200x1200** pixels
* File format - **Quicktime** (.mov)
* Video codec - **H.264**
* Limit bitrate to: **24576 kbps**
* Framerate: **29.97**
* Audio: **Mono AIF** format as a separate file.
* **Watchout runs on Windows (XP!)** so you'll need to have your files on a drive that's formatted for Windows. MS-DOS FAT32. Individual files cannot exceed 4GB. [Directions on how to format your drive.](https://discussions.apple.com/thread/4805253)

##Tutorial Issues
* Editing from Premier and Photoshop
* Re-using compositions for efficiency
* Pre-rendering versus RAM Preview
* Exporting with sound
* Final Cut Pro templates


***

# Out-of-date

## Debugging Tips for OF Video Player
* Are all the ethernet cables plugged in?
* Are you playing the correct player on the correct computer (left, middle, right)?
* Check your settings.xml files for each.
   * Check the video file name.

## Using the OF Video Player
* **[Add the OF VideoPlayer files](https://www.dropbox.com/sh/ttu8grlhbvktjcj/AADysbXXhais9cJ2o06tjCRCa?dl=0) to your Dropbox folder.** 
   * Create 1 set for every movie you would like to test.
   * This is how they will be synced to both the computers @ITP and @IAC.
* Replace **left.mov**, **middle.mov** and **right.mov** in the Left, Middle, Right folders with your own files.
* Launch **oscSenderExampleDebugFrames** from the Left, Middle and Right folders on the left, middle and right computers.