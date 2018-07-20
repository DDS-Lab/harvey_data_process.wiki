Welcome to the harvey_data_process wiki!


# Data preparation

- labels.geojson: with bounding boxes location, uid, class type (damaged or non-damaged buildings), and tiff id (2048 x 2048 tiff names)

- a folder of tif chips of the size 2048 * 2048. Every chip contains at least one bbox. 


## 1. Manual inspect and remove bad bounding boxes
- Plot bounding boxes over big tiffs with bbox uids. Manual record the uids of bad labels
- Delete uids of bad labels from geojson, form a new geojson label file


## 2. Train-test split
- Split training and test data to 7 : 3
- Split geojson file to form training label geojson file and test label geojson file

## 3. Get statistics of training and testing data
- number of training big chips:
- number of test big chips:
- number of training bboxes for class 1:
- number of training bboxes for class 2:
- number of test bboxes for class 1:
- number of test bboxes for class 2: 




