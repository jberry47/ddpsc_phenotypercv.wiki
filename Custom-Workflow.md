### Custom Workflow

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
To help ease the burden, these are the functions that currently exist in each header file. 

#### color_calibration.h
```C++
float extractRGB_chips(Mat img,Mat &mask);
MatrixXd getRGBarray(Mat img);
void get_standardizations(Mat img, float &det, MatrixXd &rh,MatrixXd &gh,MatrixXd &bh);
Mat color_homography(Mat img, MatrixXd r_coef,MatrixXd g_coef,MatrixXd b_coef);
Mat CLAHE_correct_rgb(Mat img);
Mat CLAHE_correct_gray(Mat img);
Mat nonUniformCorrect(Mat img, int kernel_siz);
Mat grayCorrect(Mat img);
```

#### feature_extraction.h
```C++
float get_fd(Mat mask);
vector<double> get_shapes(vector<Point> cc,Mat mask);
Mat get_color(Mat img,Mat mask);
Mat get_nir(Mat img,Mat mask);
int is_oof(Mat img);
vector<Point> keep_roi(Mat img,Point tl, Point br, Mat &mask);
```

#### machine_learning.h
```C++
void trainSVM(Mat img, Mat mask, string fname);
Mat predictSVM(Mat img, string fname);
float calcSVM(Vec3b pixel,Ptr<SVM> svm);
void trainBC(Mat img, Mat mask, string fname);
Mat predictBC(Mat img, string fname);
float calcBC(Vec3b pixel,Ptr<SVM> bc);
````

#### miscellaneous.h
```C++
extern int roi_size;
extern Mat src, src1, dst, selMat,gray;
extern int counter;
extern vector<float> grays;

extern int threshold_value;
extern int threshold_type;
extern int max_value;
extern int max_type;
extern int max_BINARY_value;

void split(const string& s, char c, vector<string>& v);
void onMouse( int event, int x, int y, int f, void* );
void kMouse( int event, int x, int y, int f, void* );
void grayMouse( int event, int x, int y, int f, void* );
void showImage(Mat img, string title);
void find_and_measure_selection(vector<vector<Point> > sel_contours,vector<vector<Point> > pred_contours, string color, Mat &map, int threshold_value,string shape_fname, string color_fname, string orig_fname,vector<Mat> split_lab);
void selectionGUI(Mat orig, string orig_fname,Mat mask, int size, string shape_fname, string color_fname, int threshold_value);
void confusionGUI(Mat orig, Mat predicted, Mat labeled, int size);
```

#### morphology.h
```C++
Mat find_endpoints(Mat input);
Mat find_branchpoints(Mat input);
Mat length_filter(Mat input, int size);
Mat prune(Mat input, int size);
Mat segment_skeleton(Mat input, bool colored=false);
Mat find_leaves(Mat skel, Mat tips);
Mat add_stem(Mat classified_skel, Mat full_skel);
Mat fill_mask(Mat mask, Mat classified_in);
vector<vector<double> > get_leaf_info(Mat classified_skel, Mat filled_mask);
```

#### spatial_calibration.h
```C++
Mat find_endpoints(Mat input);
Mat find_branchpoints(Mat input);
Mat length_filter(Mat input, int size);
Mat prune(Mat input, int size);
Mat segment_skeleton(Mat input, bool colored=false);
Mat find_leaves(Mat skel, Mat tips);
Mat add_stem(Mat classified_skel, Mat full_skel);
Mat fill_mask(Mat mask, Mat classified_in);
vector<vector<double> > get_leaf_info(Mat classified_skel, Mat filled_mask);
```