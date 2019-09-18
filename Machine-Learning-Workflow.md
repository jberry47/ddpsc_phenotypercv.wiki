### Machine Learning Workflow
1. Make training image as a collage of several test images
2. Use the pencil tool in ImageJ and draw over all features of interest
3. Convert to Lab, split channels, and find L
4. Threshold the image to get the feature mask and save it
5. Train naive Bayes or SVM using ML_CREATE specifying classifier type
6. Check the classifier prediction using either ML_PRED specifying classifier type
7. If prediction is satisfactory, process images using ML_PROC specifying classifier type

<img src="https://github.com/jberry47/ddpsc_phenotypercv/blob/master/www/machine_learning_graphic.png" width="816" height="250"></img>

The processing step consists of four phases:
1. Click only the gray scale color chips from black to white
2. Feature prediction of input image
3. Threshold the prediction to isolate features
4. Click on the features to measure. If there are different types of features that you'd like to consider separate, currently only three different features are supported and you can specify them by which type of mouse click you use. Left = red, right = green, middle = blue. 

<img src="https://github.com/jberry47/ddpsc_phenotypercv/blob/master/www/machine_learning_example_graphic.png" width="816" height="700"></img>