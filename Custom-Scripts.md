### Custom Scripts

It is possible to create your own workflow using the functions that come with PhenotyperCV if you are familiar with C++. The functions that make up PhenotyperCV exist in header files so all you have to do is add a single include `#include <phenotypercv.h>` to your source file and link the files when compiling. For instance if you'd like to combine parts of the ChArUco workflow with parts of the machine learning workflow, you can do that in a custom workflow. Full disclosure, I do not have documentation for the individual functions (yet). You will need to look at the header files and determine the proper parameters. An example of a custom source file, cmake file, and commands to link all the headers is here. 
#### Setup

#### main.cpp
```C++
#include <phenotypercv.h>

namespace {
const char* keys =
     "{i||Input image}";
}

int main(int argc, char *argv[]){
     CommandLineParser parser(argc, argv, keys);

     //-- EXAMPLE OF CUSTOM WORKFLOW --
     Mat inputImage = imread(parser.get<string>("i"));
     Mat CLAHE_corrected = CLAHE_correct_rgb(inputImage);
     imwrite("clahe_corrected.png",CLAHE_corrected);
     //-- END EXAMPLE --

     return(0);
}
```
 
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
find_package(OpenCV REQUIRED)
find_package (Eigen3 REQUIRED NO_MODULE)
find_library(ZBAR_LIBRARIES NAMES zbar)
find_path(ZBAR_INCLUDE_DIR Decoder.h PATH_SUFFIXES zbar)
include_directories(${OpenCV_INCLUDE_DIRS})
include_directories(${PhenotyperCV_dir}/include)
add_executable(${Project_name} ${your_file})
target_link_libraries(${Project_name} ${OpenCV_LIBS} ${ZBAR_LIBRARIES})
```

Then in the directory of your source and cmake files
```bash
mkdir custom && cd custom
touch main.cpp
#edit your source file(s) with whatever editor you wish
touch CMakeLists.txt
#copy and paste the above file and make the required edits
mkdir build && cd build
cmake ..
make
```

To see all the different functions that are already made, please see the [header](Header-Files) files for a full list of what each header file contains. Again full documentation is coming but for now you just have to look. 