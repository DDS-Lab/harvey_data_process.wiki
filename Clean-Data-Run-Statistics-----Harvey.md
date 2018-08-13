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

on ssd_xView

- train data (harvey_train_tomnod_2class_aug.record)

* INFO:root:Max chips per resolution: 25972 
* INFO:root:Tot Box: 212175
* INFO:root:Chips: 17315
* for class: 1
* augmentation applied:  26035
* num of black small chips removed:  996
* num of small chips containing clouds: 46
* num of original class 1 bboxes:  26490  (original + shifted chips)
* num of original class 2 bboxes:  66170   (original + shifted chips)
* num of class 1 bbox augmented:  71134
* num of class 2 bbox augmented:  48381
* num of class 1 bbox in total:  97624
* num of class 2 bbox in total:  114551
* num of original chips that contain class 1:  5933
* num of original chips that cntain class 2 bboxes:  15007
* num of class 1 chips augmented:  25227
* num of class 2 chips augmented:  16216
* number of chips added by shift:  3283
* num of chips that contain class 1 bbox in total:  31160
* num of chips that contain class 2 bbox in total:  31223
* INFO:root:saved: 43350 train chips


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


# SSD 2class + no augmentation

on 54.244.179.66 (ssd_tomnod_2class_noaug)

train data

* INFO:root:Max chips per resolution: 21121 
* INFO:root:Tot Box: 67632
* INFO:root:Chips: 14081
* num of black small chips removed:  985
* num of small chips containing clouds: 45
* num of original class 1 bboxes:  7714
* num of original class 2 bboxes:  59918
* num of class 1 bbox augmented:  0
* num of class 2 bbox augmented:  0
* num of class 1 bbox in total:  7714
* num of class 2 bbox in total:  59918
* num of original chips that contain class 1:  2699
* num of original chips that cntain class 2 bboxes:  13023
* num of class 1 chips augmented:  0
* num of class 2 chips augmented:  0
* number of chips added by shift:  0
* num of chips that contain class 1 bbox in total:  2699
* num of chips that contain class 2 bbox in total:  13023
* INFO:root:saved: 14081 train chips

# Tomnod 1 class + Augmentation 

train:

* INFO:root:Max chips per resolution: 8736 
* INFO:root:Tot Box: 93853  (ONLY class 1 chips)
* INFO:root:Chips: 5824
* for class: 1
* augmentation applied:  21161
* num of black small chips removed:  994
* num of small chips containing clouds: 47
* num of original class 1 bboxes:  27948
* num of original class 2 bboxes:  10738
* num of class 1 bbox augmented:  65905
* num of class 2 bbox augmented:  0
* num of class 1 bbox in total:  93853
* num of class 2 bbox in total:  10738
* num of original chips that contain class 1:  5824
* num of original chips that cntain class 2 bboxes:  3455
* num of class 1 chips augmented:  21161
* num of class 2 chips augmented:  0
* number of chips added by shift:  3518
* num of chips that contain class 1 bbox in total:  26985
* num of chips that contain class 2 bbox in total:  3455
* INFO:root:saved: 26985 train chips

- val data

* INFO:root:Max chips per resolution: 964 
* INFO:root:Tot Box: 2270
* INFO:root:Chips: 643
* num of black small chips removed:  298
* num of small chips containing clouds: 11
* num of original class 1 bboxes:  2270
* num of original class 2 bboxes:  916
* num of original chips that contain class 1:  643
* num of original chips that cntain class 2 bboxes:  345
* INFO:root:saved: 643 test chips



test dat

* INFO:root:Max chips per resolution: 892 
* INFO:root:Tot Box: 1720
* INFO:root:Chips: 595
* num of black small chips removed:  0
* num of small chips containing clouds: 9
* num of original class 1 bboxes:  1720
* num of original class 2 bboxes:  911
* num of original chips that contain class 1:  595
* num of original chips that cntain class 2 bboxes:  329
* INFO:root:saved: 595 test chips


# Tomnod 1 class no augmentation

* INFO:root:Max chips per resolution: 3589 
* INFO:root:Tot Box: 7327
* INFO:root:Chips: 2393
* num of black small chips removed:  985
* num of small chips containing clouds: 45
* num of original class 1 bboxes:  7327
* num of original class 2 bboxes:  4113
* num of class 1 bbox augmented:  0
* num of class 2 bbox augmented:  0
* num of class 1 bbox in total:  7327
* num of class 2 bbox in total:  4113
* num of original chips that contain class 1:  2393
* num of original chips that cntain class 2 bboxes:  1335
* num of class 1 chips augmented:  0
* num of class 2 chips augmented:  0
* number of chips added by shift:  0
* num of chips that contain class 1 bbox in total:  2393
* num of chips that contain class 2 bbox in total:  1335
* INFO:root:saved: 2393 train chips