### Custom Scripts

It is possible to create your own workflow using the functions that come with PhenotyperCV if you are familiar with C++. The functions that make up PhenotyperCV exist in separate header and source files so in order to access them, all you have to do is add the includes to your source file and link the files when compiling. For instance if you'd like to combine parts of the ChArUco workflow with parts of the machine learning workflow, you can do that in a custom workflow. Full disclosure, I do not have documentation for the individual functions (yet). You will need to look at the header files and determine the proper parameters. An example of a custom source file, cmake file, and commands to link all the headers is here. 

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

namespace {
const char* keys =
     "{i||Input image}";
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
And make a cmake list file so all the libraries can be linked easily and properly. 
#### CMakeLists.txt
```CMAKE
# Should only have to modify these three lines
#-----------------------------------------------------------------------------------------------
set(Project_name your_project)
set(PhenotyperCV_dir "/path/to/ddpsc_phenotypercv")
set(your_file "main.cpp")
#-----------------------------------------------------------------------------------------------

project (${Project_name})
cmake_minimum_required (VERSION 2.6)
set (CMAKE_CXX_STANDARD 11)
set (CMAKE_CXX_FLAGS -Wno-narrowing)

find_package( OpenCV REQUIRED )
find_package (Eigen3 REQUIRED NO_MODULE)
include_directories( ${OpenCV_INCLUDE_DIRS} )

include_directories(${PhenotyperCV_dir}/include)
file(GLOB SOURCES "${PhenotyperCV_dir}/src/*.cpp")
get_filename_component(full_path_test_cpp ${PhenotyperCV_dir}/src/phenotypercv.cpp ABSOLUTE)
list(REMOVE_ITEM SOURCES "${full_path_test_cpp}")

add_executable(${Project_name} ${your_file} ${SOURCES})

target_link_libraries( ${Project_name} ${OpenCV_LIBS} )
```
Then in directory of your source and cmake file
```bash
mkdir build
cmake ..
make
```

To see all the different functions that are already made, please see the [header](Header-Files) files for a full list of what each header file contains. Again full documentation is coming but for now you just have to look. 