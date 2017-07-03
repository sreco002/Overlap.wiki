### testApp.h 

#include "ofMain.h"

#include "trackingManager.h"	

#include "calibrationManager.h"

#include "buttonTrigger.h"

#include "typingScene.h"

#include "pongScene.h"

enum{
	
	MODE_TRACKING,	MODE_CALIBRATING,	MODE_TEST, MODE_DRAW,  MODE_TYPING, MODE_PONG


//----- scenes

		trackingManager			TM;
		calibrationManager		CM;
	
		buttonTrigger			BT;
		eyePlotterTestApp	    eyeApp;
		typingScene		 typeScene;
		pongScene		 ponger;

	
	
		ofPoint eyeSmoothed;
		ofPoint screenPoint;
		float waitFpsTime;
		float timeSince;
	
		int mode; 
	
		bool bMouseSimulation;
		bool bMouseEyeInputSimulation;
	
		//------ drawing
		void drawHelp();
	
		static const float rotSmooth = .9;//?????

	
};






/--------------------------------------------------------------
### testApp::testApp(){

}                                                  

//--------------------------------------------------------------
void testApp::setup(){

	
	//---- setup standard application settings
TestApp SETUP 
	
	we are in tracking Mode
	Setup the Tracking Manager TM
	Set up the Calibration Manager CM
	Set up the Type of Scene , if reading letters, show alphabet
	ofPoint eyeSmoothed is set at (0,0,0);
	Set up  the eyePlotterTestApp eyeApp
	Set up a pong scene ponger , ball randomly jumping to be followed
	Set up buttonTrigger BT to display catch me on the screen
        initialize float timeSince to 0;
	initialize boolean bMouseSimulation  to false;
	initialize boolean bMouseEyeInputSimulation to false;
	


//---------------------------------------------------------
void testApp::update(){

	ofBackground(72,72,72);
	
	update the tracking manager (and internally, its input manager) TM
	update the calibration manager CM
	check with the Calibration Manager if we are in auto mode , if yes
        CM .bAutomatic and CM.bAmInAutodrive and CM.bInAutoRecording
		check with the Tracking Manager if we have an Eye on this Frame , if yes
                record some points with the Tracking Manager,  TM.getEyePoint();
			CM.fitter.registerCalibrationInput(trackedEye.x,trackedEye.y); function from pointFitter
			CM.inputEnergy = 1;
		}
	}
	
	if (!bMouseSimulation){
	// smooth eye data in...
		if (CM.fitter.bBeenFit){
			
			ofPoint trackedEye;
			
			if (bMouseEyeInputSimulation) {
				trackedEye.x = mouseX;
				trackedEye.y = mouseY;
			} else {
				trackedEye = TM.getEyePoint();
			}

			screenPoint = CM.fitter.getCalibratedPoint(trackedEye.x, trackedEye.y);
			eyeSmoothed.x = CM.smoothing * eyeSmoothed.x + (1-CM.smoothing) * screenPoint.x;
			eyeSmoothed.y = CM.smoothing * eyeSmoothed.y + (1-CM.smoothing) * screenPoint.y;
		}
		
	} else {
		
		eyeSmoothed.x = mouseX;
		eyeSmoothed.y = mouseY;
	}

	
	if (mode == MODE_TEST){
		ofPoint pt = eyeSmoothed;
		if (BT.update(pt.x, pt.y)){
			BT.x = ofRandom(100,ofGetWidth()-100);
			BT.y = ofRandom(100,ofGetHeight()-100);
		}
	}
	
	if( mode == MODE_DRAW ){
		ofPoint pt = eyeSmoothed;
		//if( ofGetElapsedTimef() - timeSince >= 1.0/8.0 ){
			
			//To test with mouse comment this line and uncomment the line below
			eyeApp.update( pt.x, pt.y);
			//eyeApp.update( mouseX, mouseY );
			
		//	timeSince = ofGetElapsedTimef();
		//}
	}
	
	if (mode == MODE_TYPING){
		ofPoint pt = eyeSmoothed;
		typeScene.update(pt.x, pt.y);
	}
	
	if (mode == MODE_PONG){
		ofPoint pt = eyeSmoothed;
		ponger.update(pt.x, pt.y);
	}
	
}

//--------------------------------------------------------------
void testApp::draw(){

	
	ofSetColor(255, 255, 255);
	
	if (mode == MODE_TRACKING)			TM.draw();
	if (mode == MODE_CALIBRATING)		CM.draw();
	if (mode == MODE_TEST)				BT.draw();
	if (mode == MODE_DRAW )				eyeApp.draw();
	if (mode == MODE_TYPING)			typeScene.draw();
	if (mode == MODE_PONG)				ponger.draw();
		
	// draw a green dot to see how good the tracking is:
	if (CM.fitter.bBeenFit || bMouseSimulation){
		ofSetColor(0,255,0,120);
		ofFill();
		ofCircle(eyeSmoothed.x, eyeSmoothed.y, 20);
	}
	
	if (TM.IM.bRecord) {
		ofSetColor(255, 0, 0);
		ofFill();
		ofRect(0, ofGetHeight()-10, 10, 10);
	}
	
	if (mode != MODE_TRACKING) {
		ofEnableAlphaBlending();
		ofSetColor(255, 255, 255, 120);
		TM.drawInput(0, 0, TM.IM.width/4, TM.IM.height/4, TM.IM.width/4, 0, TM.IM.width/4, TM.IM.height/4);	
		ofDisableAlphaBlending();
	}
	
	ofSetColor(255, 255, 255);
	ofDrawBitmapString("FrameRate: " + ofToString(ofGetFrameRate(), 5), 1, ofGetHeight() - 20);

}

//--------------------------------------------------------------
void testApp::keyPressed(int key){
	
	
	switch (key){
			
		case	OF_KEY_RETURN:
			mode ++;
			mode %= 6; // number of modes;
			break;
			
		case	'm':
		case	'M':
			bMouseSimulation = !bMouseSimulation;
			break;
			
		case	'r':
		case	'R':
			if (TM.IM.bRecord) TM.IM.stopRecord();
			else TM.IM.startRecord();
			break;
			
		case	'n':
		case	'N':
			bMouseEyeInputSimulation = !bMouseEyeInputSimulation;
			break;
			

		case	'f':
		case	'F':
			ofToggleFullscreen();
			break;
			
		case	'c':
		case	'C':
			TM.setOriginalPosition();
			break;
			
		case 'x':
		case 'X':
			TM.bOriginalPositon = false;
			break;
			
			
	}
	
	if (mode == MODE_CALIBRATING){
		CM.keyPressed(key);
	}
}

//--------------------------------------------------------------
void testApp::keyReleased(int key){

}

//--------------------------------------------------------------
void testApp::mouseMoved(int x, int y ){
	
}

//--------------------------------------------------------------
void testApp::mouseDragged(int x, int y, int button){
	
	if (mode == MODE_TRACKING)			TM.mouseDragged(x, y, button);
	if (mode == MODE_CALIBRATING)		CM.mouseDragged(x, y, button);

}

//--------------------------------------------------------------
void testApp::mousePressed(int x, int y, int button){

	
	if (mode == MODE_TRACKING)			TM.mousePressed(x, y, button);
	if (mode == MODE_CALIBRATING)		CM.mousePressed(x, y, button);


}

//--------------------------------------------------------------
void testApp::mouseReleased(int x, int y, int button){
	
	if (mode == MODE_TRACKING)			TM.mouseReleased();
	if (mode == MODE_CALIBRATING)		CM.mouseReleased(x,y,button);

}

//--------------------------------------------------------------
void testApp::resized(int w, int h){

}

class testApp : public ofBaseApp {

	public:

		testApp();
		void setup();
		void update();
		void draw();

		void keyPressed  (int key);
		void keyReleased(int key);
		void mouseMoved(int x, int y );
		void mouseDragged(int x, int y, int button);
		void mousePressed(int x, int y, int button);
		void mouseReleased(int x, int y, int button);
		void resized(int w, int h);

		//----- scenes

		trackingManager			TM;
		calibrationManager		CM;
	
		buttonTrigger			BT;
		eyePlotterTestApp	        eyeApp;
		typingScene			typeScene;
		pongScene			ponger;

	
		ofPoint eyeSmoothed;
		ofPoint screenPoint;
		float waitFpsTime;
		float timeSince;
	
		int mode; 
	
		bool bMouseSimulation;
		bool bMouseEyeInputSimulation;
	
		//------ drawing
		void drawHelp();
	
		static const float rotSmooth = .9;

	
};

#endif

    