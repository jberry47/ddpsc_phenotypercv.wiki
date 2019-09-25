### Custom Scripts

It is possible to create your own workflow using the functions that come with PhenotyperCV if you are familiar with C++. The functions that are run exist in separate header and source files so in order to access them, all you have to do is add the includes in your source file and link the files when compiling. For instance if you'd like to combine parts of the ChArUco workflow with parts of the machine learning workflow, you can do that in a custom workflow. Full disclosure, I do not have documentation for the individual functions (yet). You will need to look at the header files and determine the proper parameters. An example source file linking all the headers is here. 

#### main.cpp
```C++
#include <opencv2/opencv.hpp>
#include "opencv2/ximgproc.hpp"
#include <opencv2/aruco/charuco.hpp>
#include <opencv2/ml.hpp>
#include <iostream>
#include <fstream>
#include <stdio.h>
#include <string>
#include <math.h>
#include <Eigen/Dense>

#include <morphology.h>
#include <spatial_calibration.h>
#include <color_calibration.h>
#include <feature_extraction.h>
#include <miscellaneous.h>
#include <machine_learning.h>

using namespace cv;
using namespace cv::ml;
using namespace std;
using namespace Eigen;
using namespace ximgproc;

const char* keys =
     "{i||Input image}"
}

int main(int argc, char *argv[]){
     CommandLineParser parser(argc, argv, keys);

     //-- Insert your custom workflow here --
     //-- this is just an example --
     Mat inputImage = imread(parser.get<string>("i"));
     Mat CLAHE_corrected = CLAHE_correct_rgb(inputImage);
     imwrite("clahe_corrected.png",CLAHE_corrected);
}
```
