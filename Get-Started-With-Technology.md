### Format
- Full Dimensions: 11520 x 1080 (972 of which are viewable)
- 2/3rds Dimensions: 7680 x 720 (648 of which are viewable)
- Bottom 108-ish pixels are cut-off
- "Audience Center" is ~44% of the width and ~45% of the height
- See [Column Layout](http://itp.nyu.edu/varwiki/BigScreens/Columns)
- See [Man on Screen Photoshop Template]()

### Video
- File format: Quicktime (.mov)
- Codec: Photo JPEG
- H.264 does not support the resolution we need!
- Rendering out to 50% resolution looks fine in highly textured / "photo-realistic" video 
- **IMPORTANT** Render a 10s clip for testing before rendering your whole timeline

### Sound
- Export as Mono
- Play the **entire** soundtrack and watch the levels to make sure it doesn't go into the red.

#### Tutorials
- [Tips for Shooting Video](https://github.com/ITPNYU/BigScreens/wiki/Tips-for-shooting-video)
- [Stitching Videos Tutorial](https://github.com/ITPNYU/BigScreens/wiki/Stitching-Videos)
- [After Effects Tutorial](https://github.com/ITPNYU/BigScreens/wiki/After-Effects-Tutorials)
- [After Effects + Premier Tutorial](https://github.com/ITPNYU/BigScreens/wiki/Premiere-Tutorials)
- [Cinder + Final Cut Pro Tutorial](https://github.com/ITPNYU/BigScreens/wiki/Cinder-or--oF-and--Final-Cut-Pro-rendering-tips)

#### Rendering + Playing
- After Effects Rendering Template in _Utils2017>>Templates>>Adobe After Effects_
- App for Playing Video in _Utils2017>>MoviePlayer_
   - Drop .mov file into assets folder.
   - Edit settings file in assets folder to point to correct file and specify dimensions, looping, fullscreen, etc.
   - You may need to _chmod 777_ (change permissions) on the MoviePlayer's executable file in order for it to run.
      * Open the Terminal app
      * Type _chmod 777 _
      * Right click on the MoviePlayer app and select "Show Package Contents"
      * Navigate to Contents >> MacOS >> MoviePlayer
      * Drop the MoviePlayer app into the Terminal window after _chmod 777 _
      * Hit enter.

### Processing - [Like P5, but in Java](https://github.com/processing/p5.js/wiki/Processing-transition)
- [Download Processing](https://processing.org/download/)
- Processing OSC Messenger Example in _Utils2017>>Processing_

### Open Frameworks
- OF OSC Messenger Example in _Utils2017>>OF_
- Please compile your app to get it onto the trashcan.

### Cinder
- Cinder OSC Messenger Example in _Utils2017>>Cinder_
