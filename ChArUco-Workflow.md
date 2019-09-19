### ChArUco Workflow
1. Create a board using CHARUCO_CREATE
```bash
PhenotyperCV -m=CHARUCO_CREATE -d=10 -nx=5 -ny=7 -mw=0.04 -aw=0.02
```
2. Print the board and take many pictures of it from all angles and orientations
3. Make camera calibration file using CHARUCO_CALIB
```bash
find Images/ -name "*.png" > calib_list.txt
PhenotyperCV -m=CHARUCO_CALIB -ci=calib_list.txt -d=10 -nx=5 -ny=7 -mw=0.04 -aw=0.02 -cc=camera_calibration.yaml
```
4. Warp input image to orthogonal plane projection using CHARUCO_EST
```bash
PhenotyperCV -m=CHARUCO_EST -i=test_imgs/plate.jpg -d=10 -nx=5 -ny=7 -mw=0.04 -aw=0.02 -cc=camera_calibration.yaml
```

<img src="https://github.com/jberry47/ddpsc_phenotypercv/blob/master/www/charuco_graphic.png" width="816" height="280"></img>