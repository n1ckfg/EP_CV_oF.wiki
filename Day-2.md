Day 2
Tracking brightness and colour
Difference tracking, motion detection, and background removal
Camera calibration and perspective distortion removal
Optical flow and contour detection
Basic face detection

20 jun 17
openFrameworks workshop notes
      
      0.  Setup, .cpp and .h files

Variables
	Types, *pointers, &references
What’s the difference? A reference is a “read-only” pointer. In oF you’ll have to learn to use pointers, but you don’t have to start out using references if you don’t want to.

Functions
	Return types, parameters, arguments

Conditionals
	if, else

Loops
	for, while

Arrays
	Vectors:
 
	vector<stroke *> strokes;
     // ...each stroke has
vector <ofVec3f *> points

strokes[strokes.size()-1] -> points.size()

strokes[strokes.size()-1] -> points.push_back(new ofVec3f(mouseX, mouseY, 0))
        
stroke s = *strokes[i];
s.run();
// ...this means the same thing as
strokes[i] -> run();

strokes.push_back(new stroke(fgColor));

strokes[strokes.size()-1] -> refine();


Classes
	includes, preprocessor directives, constructors, destructors



Sun. 31 jan 16
Rendering to FBOs
http://openframeworks.cc/documentation/gl/ofFbo/

This is the standard way to apply fragment shaders to your screen output--draw to your FBO, then feed the texture to your shader. Working well with ofxISF.

Sun. 2 aug 15

Notes on organizing header files:
main.cpp only ever uses oF’s header and the app’s header.
#include "ofMain.h"
#include "ofApp.h"

2. ofApp.h needs oF and all its ofxAddons or other classes:
#include "ofMain.h"
#include "ofxAddon.h"

3. ofApp.cpp just needs its own header:
#include "ofApp.h"

4. ofxAddon.h needs oF and any other ofxAddon or class it’s using: 
#include "ofMain.h"
#include "otherOfxAddon.h”

5. ofxAddon.cpp just needs its header: 
#include "ofxAddon.h"

      6. ofxAddons that include each other must use header guards:
 	#pragma once

7. If your compiler doesn’t support this, you’ll need to add at the beginning and end:
#ifndef TESTAPP_H
#define TESTAPP_H
//
#endif


Sat. 1 aug 15

Recovering older oF projects and updating them so they’ll compile.

I. Organization.
Your project MUST be exactly three levels deep in your oF folder: /oF/dir/dir/project
You can move the project folder, as long as it stays three levels deep.
Minor oF versions are generally forward compatible.
Major oF versions will need new project files generated using the Project Generator.

II. Project Generator
Don’t hesitate to regenerate project files—for a simple project, this will usually be much faster than actually figuring out the cause of your problem.
Check the project’s addons.make file for ofxAddons used.
Get the latest versions of the addons from ofxAddons.com.
Run the Project Generator, select the ofxAddons, and generate a new empty project.
Copy the contents of /project/bin/data over.
Copy source files over from /project/src and revise as needed. For a simple project, the changes you have to make to the actual source between oF versions are often quite trivial.

