## Eye Tracking Research

One Eye Tracking method uses video images from which the eye position is extracted. Other methods use search coils or are based on the electrooculogram.

***

**Head mounted camera**
***
[How to build DIY ](http://rmantiuk.strony.wi.ps.pl/projects/diy/data/How_to_build_DIY.pdf)
1. Webcam Mixrosoft LifeCam VX-1000 
1. Safety glasses 
1. IR LED 
1. Carbon resistor 1/4W 22R 
1. Negative film 20 cm 
1. Aluminum wire ø 5mm 30 cm 
1. Mounting strips 2.4mm x 100mm 
1. Heat shrinkable tube ø 10mm 

https://www.techwalla.com/articles/how-to-get-microsoft-lifecam-cinema-to-work-on-a-mac

other reference 
Jason  S.Babcock  and  Jeff  B.  Pelz.  
Building  a  lightweight  eyetracking  headgear.  Eye Tracking Research & Application, Texas, 2004. 
https://www.researchgate.net/publication/220811037_Building_a_lightweight_eyetracking_headgear

**How does it work?**
center of puil marked in red dot 
pupil outlided in white
https://www.youtube.com/watch?v=9GrUyW7yNXI
vision field reflected in IR
code : https://github.com/xef6/eyetracker

Students test DIY eye tracker
https://www.youtube.com/watch?v=nOg1RHQSRzs 
Denver Students implemanting eye tracker glasses

https://www.youtube.com/watch?v=JbpjJkSXAcA 
Nancy

***

**Pukinje** Pupil Centre Corneal Reflection technique.

***

 A light source is used to cause reflection patterns on the cornea and pupil. A camera capture an image of the eye. Direction of the gaze is calculated using the angles & distances 
https://www.researchgate.net/figure/222135492_fig3_Fig-5-Pupil-corneal-reflection-technique
https://latin.ime.usp.br/media/papers/pdf/EyeGazeTrackingTechniquesForInteractiveApplicationsCVIU05.pdf

**3D Gaze Tracking and Automatic Gaze Coding from RGB-D Cameras** https://infoscience.epfl.ch/record/200302/files/FunesMora_CVPRW_2014.pdf
investigations for the dvpt of 3D gaze sensing solutions from consumer RGB-D sensors, and their use for the inference of visual attention in natural dyadic interactions 

Robust remote gaze estimation method based on multiple geometric transforms
http://opticalengineering.spiedigitallibrary.org/article.aspx?articleid=2427701

Illustration of the algorithm to track the eye’s pupil and corneal
reflection spot. http://gazeinteraction.blogspot.co.uk/2011/02/

A self-calibrating, camera-based eye tracker for the recording of rodent eye movements" However, video eye trackers typically require a calibration procedure in which the subject must look at a series of points at known gaze angles...." "http://journal.frontiersin.org/article/10.3389/fnins.2010.00193/full

* (A) The image of a rat eye under infrared illumination. The dark circular spot is the pupil, while the bright round spot is the reflection of the infrared light source on the surface of the cornea (i.e., the corneal reflection, CR). Other, non-circular reflection spots are visible at the edges of the eyelids. 
* (B) The color map shows the image areas in which the presence of circular features is more likely according to a fast radial symmetry transform. The rough location of both the pupil and CR is correctly extracted. 
* (C) Following the application of the fast radial symmetry transform (see B), the rough centers of the pupil (blue cross) and CR (red spot) are found. 
* (D) A Sobel (edge finding) transform is applied to the image of the eye to find the boundaries of the pupil (gray ring) and CR (white ring). Note that the eye is shown at higher magnification in this panel (as compared to A–C). 
* (E) The previously found rough center of the pupil (see C) is used as a seed point to project a set of “rays” (blue lines) toward the boundary of the pupil itself. The Sobel-filtered image is sampled along each ray and when it crosses a given threshold (proportional to its standard deviation along the ray), an intersection between the ray and the pupil boundary is found (intersections are shown as blue, filled circles). The same procedure is used to find a set of edge points along the CR boundary. 
* (F) An ellipse is fitted to the boundary points of the pupil (blue circle) and CR (red circle) to obtain a precise estimate of their centers.


***

**COmmercial products** TObii
https://www.tobiipro.com/learn-and-support/learn/eye-tracking-essentials/how-do-tobii-eye-trackers-work/

**Makeymakey+Glass Google** http://www.wearscript.com/en/latest/eyetracking.html 
code : https://github.com/wearscript/wearscript-docs/blob/master/eyetracking.rst