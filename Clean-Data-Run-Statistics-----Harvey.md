# Train/val/test 2048 chips #
TODO: There are fewer chips used than in geojson. Need to clean geojson

- train: 722 (580 train + 142 val)  
- test: 153
- folder name: /home/ubuntu/anyan/harvey_data/
   - harvey_train_train_bigtiff_v3
   - harvey_train_val_bigtiff_v3
   - harvey_test_bigtiff_v3


# Geojson labels

- Before manual cleaning


* The total number of bboxes for training + test: 126937
* The total number of bboxes for damaged buildings training + test: 12407
* The total number of bboxes for non-damaged buildings training + test: 114530
* The total number of 2048 chips for training + test: 1014

- Geojson cleaning
   - automatic cloud removal: 3163
   - manual removal:3508
   - total (set) : 6671


- After cleaning

* The total number of bboxes for training + test:  120277
* The total number of bboxes for damaged buildings  training + test:  12255
* The total number of bboxes for non-damaged buildings  training + test:  108022
* The total number of 2048 chips for training + test:  985  (more than actual used chips)


# SSD 2class + augmentation

- train data (harvey_train_tomnod_2class_aug.record)

deprecated
* 1. INFO:root:Max chips per resolution: 26284 
* 1. INFO:root:Tot Box: 215043
* 1. INFO:root:Chips: 17523
* 1. for class: 1
* 1. augmentation applied:  26126
* 1. num of black small chips removed:  1002
* 1. num of small chips containing clouds: 47
* 1. num of original class 1 bboxes:  27875
* 1. num of original class 2 bboxes:  66800
* 1. num of class 1 bbox augmented:  71582
* 1. num of class 2 bbox augmented:  48786
* 1. num of class 1 bbox in total:  99457
* 1. num of class 2 bbox in total:  115586
* 1. num of original chips that contain class 1:  6138
* 1. num of original chips that cntain class 2 bboxes:  15209
* 1. num of class 1 chips augmented:  25323
* 1. num of class 2 chips augmented:  16306
* 1. number of chips added by shift:  3496
* 1. num of chips that contain class 1 bbox in total:  31461
* 1. num of chips that contain class 2 bbox in total:  31515
* 1. INFO:root:saved: 43649 train chips


- val data (harvey_val_tomnod_2class.record )

* INFO:root:Max chips per resolution: 4969 
* INFO:root:Tot Box: 16134
* INFO:root:Chips: 3313
* num of black small chips removed:  298
* num of small chips containing clouds: 11
* num of original class 1 bboxes:  2368
* num of original class 2 bboxes:  13766
* num of original chips that contain class 1:  727
* num of original chips that cntain class 2 bboxes:  3015
* INFO:root:saved: 3313 test chips



- test data (harvey_test_tomnod_2class.record)

* INFO:root:Max chips per resolution: 4701 
* INFO:root:Tot Box: 13611
* INFO:root:Chips: 3134
* num of black small chips removed:  0
* num of small chips containing clouds: 9
* num of original class 1 bboxes:  1819
* num of original class 2 bboxes:  11792
* num of original chips that contain class 1:  682
* num of original chips that cntain class 2 bboxes:  2868
* INFO:root:saved: 3134 test chips