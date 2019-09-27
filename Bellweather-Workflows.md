### Bellweather Workflows
#### VIS_CH Workflow
1. Average together all the empty pots using AVG_IMGS
```bash
cat Images/SnapshotInfo.csv | grep Fm000Z | grep VIS_SV | awk -F'[;,]' '{print "Images/snapshot"$2"/"$12".png"}' | PhenotyperCV -m=AVG_IMGS
```
2. Create card_masks directory and use DRAW_ROIS to create the chip masks
```bash
mkdir card_masks
PhenotyperCV -m=DRAW_ROIS -i=average_images.png -s=8
```
3. Set the averaged image to target for color correction using SET_TARGET
```bash
PhenotyperCV -m=SET_TARGET -i=average_images.png > target_homography.csv
```
4. Run the analysis with the averaged image as background using VIS_CH
```bash
PhenotyperCV -m=VIS_CH -i=input_image.png -b=average_images.png -s=shapes.txt -c=color.txt -d=leaves.txt
```
<hr></hr>

#### VIS Workflow
1. Average together all the empty pots using AVG_IMGS
```bash
cat Images/SnapshotInfo.csv | grep Fm000Z | grep VIS_SV | awk -F'[;,]' '{print "Images/snapshot"$2"/"$12".png"}' | PhenotyperCV -m=AVG_IMGS
```
2. Run the analysis with the averaged image as background using VIS
```bash
PhenotyperCV -m=VIS -i=input_image.png -b=average_images.png -s=shapes.txt -c=color.txt -d=leaves.txt
```
<hr></hr>

#### NIR Workflow
1. Average together all the empty pots using AVG_IMGS
```bash
cat Images/SnapshotInfo.csv | grep Fm000Z | grep NIR_SV | awk -F'[;,]' '{print "Images/snapshot"$2"/"$15".png"}' | PhenotyperCV -m=AVG_IMGS
```
2. Run the analysis with the averaged image as background using NIR
```bash
PhenotyperCV -m=NIR -i=input_image.png -b=average_images.png -c=nir_gray.txt
```
<hr></hr>

In both the VIS and VIS_CH, the plant is segmented using the following protocol: 
<img src="https://github.com/jberry47/ddpsc_phenotypercv/blob/master/www/pheno3_segmentation.png"></img>

### Parallel Processing
Since the Bellweather facility produces upwards of 50-60 thousand images in an short experiment, it's a good idea to process the images in parallel. I recommend using [GNU Parallel](http://dx.doi.org/10.5281/zenodo.16303) to do the processing and it's done easily in the following manner. 
```bash
find Images/ -name "VIS_SV*" | parallel --bar -P8 ~/cuda-workspace/PhenotyperCV/Debug/PhenotyperCV -m=VIS_CH -i={} -b=average_images.png -s=shapes.txt -c=color.txt -d=leaves.txt
```
This is only an example of using VIS_CH workflow but this works just as well with any other workflow including custom workflows. 

### Output files
#### Shapes
> VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 78513 448624 0.175008 13860.8 673 1282 1407.28 584.593 21 1998.52 1499.91 2606.46 1262.9 164.149 1.01536 0.0051354 0.484527 2.06387 1.46097 0 -0.100173

Each line in the file has meta data: image name, area, hull_area, solidity, perimeter, width, height, center of mass x, center of mass y, hull verticies, ellipse center x, ellipse center y, ellipse major axis, ellipse minor axis, ellipse angle, ellipse eccentricity, circularity, roundness, aspect ratio, fractal dimension, out of frame, image quality.

#### Color
> VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 0 0 0 2 1 2 4 15 17 30 35 39 61 69 117 119 125 152 159 198 241 299 336 462 500 584 721 810 899 1033 907 1120 1170 1326 1550 1904 2190 2576 3375 3882 4653 5805 6750 7630 7640 7807 4866 3273 1586 773 309 150 82 32 34 23 14 18 9 9 2 5 6 3 1 1 1 0 1 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

Each line in the file has meta data: image name, hue histogram from 0-180 in bins of two.

#### Leaves
>VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 0 868 29.1548 65 2.22948
VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 1 3781 255.039 270 1.05866
VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 2 5668 377.69 429 1.13585
VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 3 18556 611.756 832 1.36002
VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 4 23309 320.295 340 1.06152
VIS_SV_0_z1_h1_g0_e65_v500_new_145496_0.png 5 23309 353.99 354 1.00003

For each image processed multiple entries are created, one for each leaf blade found. The meta data for this file is: image name, leaf blade number, area, euclidean distance from branch to tip, geodesic distance from branch to tip, tortuosity. 

#### NIR
> NIR_SV_0_z1_h1_g0_e18000_v500_103283_0.png 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 3 4 6 2 8 13 26 24 33 52 37 48 30 43 56 84 98 117 124 109 113 136 154 170 195 216 218 212 227 245 243 215 194 232 230 211 202 212 207 218 234 260 230 211 225 193 162 153 128 115 118 114 131 125 98 97 59 47 52 37 25 13 4 1 1 2 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0

Each line in the file has meta data: image name, grayscale histogram from 0-255