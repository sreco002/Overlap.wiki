
### Simplified algorithm to get the iris location

> 1. the ratio of iris width to eye width is about 0.42
> 1. estimate the eye center, iris 
> 1. calculate the region of interest ROI

> OR
> 1. with the eye glasses camera
> 1. the camera is always on one eye, no problem of detecting eye versus face
> 1. calibration  by clicking on the center of the eye
> 1. get the information about the location of the iris , where do you look at?
> information given by another camera on position of the face
> combine face position and iris location to translate into visual
> face forward and iris 

http://www.huffingtonpost.com/quora/how-do-our-brains-process_b_11303080.html
Ratio of dark to light region of eye reveals direction of gaze. Bottom row: Location of facial features relative to head reveals head orientation. The visual system combines head orientation and eye orientation to calculate direction of gaze.

**Other code references**
* eyewriter by Zach Lieberman, very old code and complex output
* https://webgazer.cs.brown.edu/ developped in .js , more simple , worth looking to adapt
* faceOSC by Kyle McDonal to check the tilt of the head
* ofxDLib to track ROI with a cube 







Real-Time Detection and Measurement of Eye Features from Color Images // ratio face width - iris location  
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4970150/

The transform can be adapted to search only for dark or bright regions of symmetry: dark regions can be found by considering only the negatively affected pixels, while bright regions are found by considering only positively affected pixels when computing Or and Mr.

As the iris region is darker than the surrounding area (the skin and sclera) only negatively-affected pixels are used to compute Or and Mr. The search radii are determined based on anthropomorphic constraints: **the eye width is approximately 1/5 of the face width, and the ratio of iris width to eye width is about 0.42 in young adulthood and middle age and increases with age.**

The centers of the irises are selected using geometrical and appearance constraints.

The FRST image is scanned using a sliding window of 2 × rmin size, where rmin is the minimum radius for which the transform is computed, and the minimum intensity position from each window is retained. The minimum positions that are too close to each other (their distance is less than rmin) are merged together, and the filtered minima are considered as possible iris candidates.

The iris centers are selected based on the circularity score from the symmetry transform image and geometrical conditions (the left iris center and right iris center must be positioned in the first and second half of the face width, respectively). Additionally, the confidence of the candidates that are positioned above the eyebrow area is penalized.

EyeTab: Model-based gaze estimation on unmodified tablet computers  Erroll Wood1 Andreas Bulling2  
http://www.cl.cam.ac.uk/research/rainbow/projects/eyetab/

Prediction and Production of Simple Mathematical Equations: Evidence from Visual World Eye-Tracking
http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0130766
  

mathematical model for a wide range gaze tracking system based on corneal reflections and pupil using calibrated stereo cameras and light sources. 
http://dl.acm.org/citation.cfm?id=2168610


Eye Camera Settings and Calibration Duchowski 
http://andrewd.ces.clemson.edu/talks/wsetm09/lecture.pdf