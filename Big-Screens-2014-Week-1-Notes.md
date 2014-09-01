### Basic Technical Specs on the space
- 120 feet wide x ~11 feet tall
- Pixel Space: 11520 x 947-ish (1080)
- 3840 x 1080 pixels per "computer"
- 3 computers
- 1 app that runs on all 3
- 1 optional "MPE" or "Node" server (which lives in computer 2)
- Or you can use IAC's Watchout system for pre-rendered stuff.

Prysm Screen
- Max resolution is actually 22,000 x 1920 - We're not using all of this.
- 568 tiles putting out 13w per tile

*****
### Stages of the Project & Schedule
- First 4 weeks: Brainstorming time! Weeks 3 and 4 @IAC.
- Week 5: Technical workshops.
- Week 6 : Hello 6 Screens! &  Project Proposals
- Weeks 7 and 8: 2 opportunities at IAC before mid-terms
- Weeks 9 and 10 are Mid-term Critique: Draft of your project.
- Weeks 11 and 12:  2 more opportunities before dress rehearsal
- Week 12: Dress Rehearsal. You are DONE!
- Week 13: Dec 5th SHOW!

*****
### What's in this git repo?
- Floorplan and to-scale layout of the screen
- AfterEffects templates
- Basic examples for OF Video players
- Basic examples for Web Sockets - JS
- Basic examples for Processing with MPE
- [Looks here for Cinder MPE](https://github.com/wdlindmeier/Most-Pixels-Ever-Cinder)

*****
### Brief Technical Overview

2 models:
- Central server or peer-to-peer
- 3 machines, same app on each
- settings file (XML) tells each app dimensions its drawing which portion of the 11520 screen to draw
- single server that says GO, GO, GO to keep the 3 computers in sync
- asynchronous app that's not in lock-step
   - getting data from the web
   - getting user inputs through your laptop or sensors via arduino, etc

### Technologies
- ProcessingMPE + Processing
- CinderMPE + Cinder
- oFMPE + OpenFrameworks
- NodeJSMPE + Browsers + HTML5
- Master and Client and Osc messages - Processing and OpenFrameworks
- After Effects --> OF or Watchout (takes time!!!)

# What is Big Screens Anyway?
Big Screens is pushing the boundaries of the space/time continuum!

What's possible?
[Compendium of Past Projects](http://itp.nyu.edu/varwiki/BigScreens/TheOthers)

* 3 giant dollhouses: [Stopover](http://emilywebster.com/stopover/)
* Faking "interactive": [Claptime](https://vimeo.com/2542561)
* Watercolor painting: [Momentary](http://www.youtube.com/watch?v=4C94bcJffJs)
* Animation: [Breathe Life In](https://vimeo.com/37045155)
* Live Drawing: [Inkscapes](http://adrianavarro.net/projects/inkscapes/)
* Giant flowers, interactive touch suit: [Touched By Strangers](http://artandprogram.com/touchedbystrangers/index.php?img=1)
* Giant Black and White Text: [Conditions](https://vimeo.com/channels/itpbigscreens2011/34868514)

****
The Residents!
* [Sam and Maria Paula: Annica](https://vimeo.com/84872077)
* [Ryan and Bill: Attack Zone](https://www.youtube.com/watch?v=jHctdikWrlM)

*****

### Big Screens Takes Up Space and Creates Space
* Monet's water lilies in The Orangerie
* Changing up the perception of space: Wallpapers!
   * http://demilked2.uuuploads.com/wall-mural-wallpaper/wall-mural-wallpaper-28.jpg
   * http://4.bp.blogspot.com/-IWQEoEk9c5Q/UEJBj4xjAvI/AAAAAAAACdU/9ImSSmhhI8w/s1600/rainbow+wall+murals-rainbow+wall+murals-rainbow+wall+murals.jpg
   * http://cdn.allwomenstalk.com/lifestyle.allwomenstalk.com/wp-content/uploads/2013/04/1_montmartre-paris-wall-mural.jpg
   * http://decorationideas.files.wordpress.com/2010/08/white-horse-staring-over-a-wooden-fence.jpg
   * http://artisphere.wpengine.com/wp-content/uploads/2012/03/08_newjob.jpeg
   * [Looking down on the city](http://www.interiorholic.com/photos/wall-decor-photorealistic-wall-murals.jpg)
   * [Mermaids](http://www.gowallpaper.co.uk/media/catalog/product/w/a/walltastic_mermaids_scene_wallpaper_mural_40588_4.jpg)

### Big Screens Magnifies
* [Eye and Finger](http://www.thebohmerian.com/wp-content/uploads/2012/04/a-large-scale-wall-mural-collaboration-with-french-)
* [Stipple Art] (http://arrestedmotion.com/wp-content/uploads/2011/04/5593989115_c20b1aa56a_b.jpg)
* Mount Rushmore
* [Roy Lichtenstein](http://www.artfinding.com/images/svv/1/664/roy_lichtenstein_roy_lichtenstein_19231997_crying_girl_1963-268-1.jpg)
* Chuck Close
* Richard Avedon
* Francisco Goya
* Richard Serra
* Depression era portraits

Or you can go abstract…
* Sol Lewitt
* James Turrell - Guggenheim
* Olafur Eliasson
* Rothko Red Paintings

With high-res: You can think about textures
* Illustration
* Water color
* Oil painting
* Photography

### What gives you entry into a space?
- Subway
- Tunnels
- Corridor
- Skyline
- Horizon
- Shoreline
- Desert
- Arcade
- Hall of mirrors
- Mountain range
- River
- Road
- Ship
- Train
- Plane
- Moving walkway in the airport or mall
- Assembly line
- Mail slot
- Procession: Noah's ark?
- Canyon, Fjord

### Big Screens happens over time, specifically about 3 minutes of time.
- Joke
- Commercial break
- Movie trailer
- Pop song
- Sunrise/Sunset (~2 minutes)
- Flash flood. Flash rain.
- Fire
- A trip to the bathroom
- Bumping into someone on the street
- Giving confession
- Making coffee
- Boiling 2 cups of water
- Boiling an egg
- Waiting at a red light.
- Taking the elevator up to your floor

### Big Screens is a party! you control.
- Bringing people through an experience that lasts 3 minutes.
- What emotions are they going to be feeling at 0 seconds, 15 seconds, 30 seconds, 1.30 at the end?
- What are they going to remember?
- Transport them?
- Immerse and overwhelm them?
- Get them riled up?
- Get them into a groove?
- Bore them to tears?
- Make them fidget and uncomfortable?
- Laugh and cried and see a whole life flash before their eyes.

### Magnification Through Time
* [Bill Viola - The Greeting](https://www.youtube.com/watch?v=RTPf6mHKYD0) - start at 5:00
* [Hyperlapse](http://www.theatlantic.com/technology/archive/2014/08/you-know-what-instagram-did-for-photography-this-app-could-do-the-same-for-video/379402/)

### Story-telling Arcs
* [Alien](https://www.youtube.com/watch?v=LjLamj-b0I8)
* [The Shining](https://www.youtube.com/watch?v=HEew7zvpAWE)
* [Little Children](https://www.youtube.com/watch?v=IiJLJd7cH1c)
* [The Watch](https://www.youtube.com/watch?v=OVxl__61vKI)
* [Snow Woman](https://www.youtube.com/watch?v=THwEGyBR5GM)
* [Jeopardy](https://www.youtube.com/watch?v=VCczOnvL4xk)

### Time-Space Continuum
* [Graphs of narrative arc](https://www.google.com/search?q=Narrative+Arc&um=1&ie=UTF-8&hl=en&tbm=isch&source=og&sa=N&tab=wi&ei=QDwqUonUK5ei4APDgIHQCA&biw=1201&bih=882&sei=QjwqUo2XEKXD4APJuYDICQ)
* An opportunity to play with time expressed through space: [Rauschenberg](http://classconnection.s3.amazonaws.com/788/flashcards/412788/png/automobile_tire_print1317492522782.png)