[Cinder] save frames out of your Cinder program to later compile in FCP: 
```C++
    class YOURPROJECTNAME : public AppNative {
        void prepareSettings( Settings *settings );
    }

    //Create a boolean called SAVE_IMAGE_ON (or something) so you can turn saveImage() on and off for    
    testing vs. rendering purposes
    void YOURPROJECTNAME::prepareSettings( Settings *settings ) {
        if ( SAVE_IMAGE_ON ) settings->setResizable( false );
    }

    //Create a function with the following code. Call the function as the last line of draw():
    void YOURPROJECTNAME::saveImage(){
    // pull down the current window as a surface and pass it to writeImage
        writeImage( getHomeDirectory() / "_cinder" / "! yourFolderName" / ( toString( getElapsedFrames()
        ) ".png" ), copyWindowSurface() );
        cout << "Saved Frame: " << getElapsedFrames() << endl;
    }
```

[openFrameworks] save frames out of your oF program to later compile in FCP:

```C++
    //this is the basis for saving images
    ofImage screenImg;
    screenImg.allocate(ofGetWidth(), ofGetHeight(), OF_IMAGE_COLOR);
    screenImg.grabScreen(0,0,ofGetWidth(),ofGetHeight());
    screenImg.saveImage("screenshot” + ofToString( ofGetFrameNum() ) + “.png");
```
[FCP] compile frames (PNGs), create compound clips and export:
* Open FCP and go to File > New > Library; create a library (master) for Big Screens
* A new event will automatically be created with the date; good for versioning
* Inside the event create a new project (File > New > Project)
* Go to Final Cut Pro > Preferences; under “Still Images” set the duration to 0.01667 (1/60th of a second) for 60fps
* Alternatively, you can import all your frames, select all, control + D (Modify > Change Duration) and include the total length of time you want that clip to be. For example, if you have one scene that you want to be 0:30, you’d render out 1,800 frames from your Cinder/oF program, add them all to the timeline together, select everything in the timeline, then change duration to 0:30 and every PNG’s duration will change accordingly.
* Add your sound to this Clip
* You shouldn’t have to do any further editing
* To export:
* [Master File] File > Share (or the right-most icon above the timeline) > Master File (Cmd + E)
* In the settings:
    * Format: Video and Audio
    * Video codec: Apple ProRes 422
    * Resolution: make sure it’s 11520 X 1080
    * When done: open with QuickTime or Compressor
    * Role as: Quicktime Movie

[General Tips]
* Watchout size(14200 x 1200) / MPEPlayer(11520 x 1080) - note the size difference
* Your Cinder/oF program will need two states: testing and rendering. Organize like this:
* Testing: 
    * reduce the resolution size to your screen size (so you can see everything!)
    * reduce the number of particles so the program runs closer to 60FPS
    * Rendering: 
        * do not reduce the resolution
        * don’t worry about the FPS, if you’re rendering out of Cinder, it doesn’t matter if your frame rate is lagging, because you’ll compile in FCP later
        * instead of getElapsedTime(), “getElapsedFrames()” 
        * Make sure every time you render out you save to a new folder, otherwise your PNGs from previous renders will be overwritten!!
        * If you’re rendering from a 3D graphics program like Maya or C4D, it may take up to 20 minutes to render out each frame at the full resolution. Consider using several computers to render and leaving extra time, OR reduce the resolution up to..half - but test the quality of the results on the IAC screen if you do. 