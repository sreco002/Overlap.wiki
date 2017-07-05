**5th July**

have been a part of an experience by a design curating student about Encounter ;)
ideas about the settings and sounds
+ another critical studies reference : Emmnuel Levinas a french philosopher and a book "Totality and Infinity"
will check and put it in the documentation and research

Crit sessions
show my IR eye video and the picture with the hacked on a stick
no need for Calibration if the settings provide enough depth to allow interesting shadows or projections casting

### Level ZERO of Eye contact project
* TWO HUMANS sitting and facing each other , two chairs wearing _eye contact_ devices
* the DISTANCE between them is a constant determined at the launch of the program (via a GUI) / two chairs with a table

* the COMPUTER check GAZE and HEAD positions , to send animations via projector and maybe sounds (LEVEL 1);


HARDWARE / TODO
finalize version with PS3 cam
try a version with wifi cam

SOFTWARE / TODO
check https://webgazer.cs.brown.edu/


** 3rd july
tip about the eyewriter project of Zach Lieberman
very old code , still very helpful to have it to reverse engineering 
will try to use it to use it create a pseudo code and code it 
not quite sure about the addons ....
everything to old
will use the pseudo code and rewrite it

hacking PSE3 webcam 


** 1/2nd july
managed to build a IR webcam , with Sogatel webcam
the wire for the USB link are to tiny and too fragile
ok for testing but not probably for the finished product
put the webcam on a frame 
liked the look of it half robotic

**28th june**
***
thought about Eye gaze , tracking algorithm
**accuracy ?**
two people from a distance , I need to check I am looking in the direction of someone
the camera will check the position of this person.
the projector will draw visuals on this person (if projected on the face, needs to check the luminosity)
Do I need areas of interest instead of precise locations?
the longer the distance, the lower the accuracy has to be .
the project does not need high accuracy. We need to check the gaze at the face of someone in front, in a straight line.
-> calculate the distance and the angle of accuracy

http://www.cl.cam.ac.uk/research/rainbow/projects/eyetab/
 
* approach to build on the model-based “one-circle” algorithm presented in [Wang et al. 2003] which tracks gaze in RGB images
* Gaze estimation from RGB images , Detected eye-pair Coarse eye-ROIs Refined eye-ROIs

* The centre of a circular pattern is defined as the point where the most image gradient vectors intersect

**27th june**
***
Safety glasses cut in shape
Sogatel Camera IR filter replaced by negative film , checked Ok

next to be done : add IR LED in series to the camera
and mount the camera with LED on glasses with wire

try the projector box with magnifying glass and smartphone
next next : test the transmission in OF



**26th june**
***
see MINIMUM SCENARIO

**TECHNOLOGY** : it is difficult to actually write or draw with the eye, because the eye is not doing smooth movements.
the installation needs to **check only where the watcher is looking,** and not what , avoid need for too much precision
we can say it will be someone : the "performer"
( https://www.newscientist.com/article/dn22112-gaze-tracking-illusion-lets-you-draw-with-your-eyes/), 

Help from the scenario : to make the watcher follow something,
the wider the movement , the best it is 

HOW TO FORCE THE WATCHER 's EYE TO MAKE BIG MOVEMENT?

**STRATEGY**

* Watcher is the one with eye tracking system 
* Performer is followed by the eye of the watcher
* the different gazes will be taken as references for "drawing" on the performer
* Performer will move his/ her face only like in AEIO
* Drawings are planned in large scale , the Performer will catch the drawings projected. The Performer will be in front of a screen/ wall where the remaining drawings will be projected
* possibilty of displaying the different parts , the eye tracker is looking at ? on 5 different screens? https://uk.pinterest.com/pin/774408098396475619/


**PLAN**

* -> make eye tracker glasses
* -> check the feed back from the tracker
* -> check the relation between distance ( watcher/performer) and efficiency of the tracking( noticeable difference between feedbacks)
* -> create a 3D staging mock up
* -> use camera and AEIO to have data from the face of the "watcher"
* -> combine feed back from the tracker and from FaceOSc on the watcher to draw on the face of the viewer


**23th june**
***


make an installation 
one person is equipped with eye tracker glasses
looking at someone
trying to DRAW ON the person you are looking at 
manage distance to help drawing not accurately but aesthetically pleasant
maybe having an automate between them which will be activated if they look at each other

plan 
-> make eye tracker glasses
-> check the feed back from the tracker
-> create an animation with the information from the feed back
