Welcome to the harvey_data_process wiki!


# Data preparation

- labels.geojson: with bounding boxes location, uid, class type (damaged or non-damaged buildings), and tiff id (2048 x 2048 tiff names)

- a folder of tif chips of the size 2048 * 2048. Every chip contains at least one bbox. 


## 1. Manual inspect and remove bad bounding boxes
- Plot bounding boxes over big tiffs with bbox uids. Manual record the uids of bad labels 
  see: https://docs.google.com/spreadsheets/d/1cM3rtlTsm7c_epMxBTthn8443_JLlq0T1ZI9OH97jps/edit?usp=sharing 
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


## 4. Chip big tifs into smaller tifs (512 x 512)
- Chip 2048 tif into 512 tifs
- further split training data into train and validation, 7: 3
- discard black small tifs and their bboxes on the fly for train and val
- automatically removing cloud-covered bboxes on the fly for train and val
- remove small chips that do not contain any bboxes

## 5. augmentation 
- Augment damaged buildings by zooming in regions with damaged buildings
- TODO: augmentation strategy for damaged buildings
- Randomly select a portion of images to do Gaussian blur/ rotate / translate 

## 6. convert into TF-record
- convert training and validation images and bboxes to TF-record formats. 
- create .pbtxt file as label map (1: damaged buildings, 2: non-damaged buildings)



# Inference

TODO