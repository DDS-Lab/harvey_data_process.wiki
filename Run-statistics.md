# First Run #

- geojson file: just_buildings_w_uid_cleaned.geojson
- total # of bboxes: 10866 (all damaged buildings)
- unique 2048 chips in geojson: 862

# Second Run

- geojson file: just_buildings_w_uid_second_round.geojson
- total # of bboxes: 10770 (all damaged buildings) = (8999 training + 1771 test)
- unique 2048 chips in geojson: 854 (680 for training + 174 in test)


- actual chips included in train image folder: 730, test: 183

- for training data: created val / train = 0.33

  - INFO:root:Max chips per resolution: 2827 
  - INFO:root:Tot Box: 78463
  - INFO:root:Chips: 1885 (train + val 512 x 512)
  - for class: 1
  - augmentation applied:  15296
  - num of black small chips removed:  274
  - num of small chips containing clouds: 16
  - INFO:root:saved: 16585 train chips
  - INFO:root:saved: 596 test chips

- output: harvey_test_second.record (**val**) and harvey_train_second.record (train)

- **note: harvey_test_second.record is actually for validation. **
- Create a toy image set for visualizing model inferences: 146 chips from training data. This toy set contains randomly training and validation images

- augmentation applied: one training image was augmented into 15 images. 

# Third Run

- Same big tifs and geojson files as the second run, no manual inspection applied
- chipped into 256 * 256 small chips


(deprecate)
  - INFO:root:Max chips per resolution: 4782 
  - INFO:root:Tot Box: 82968
  - INFO:root:Chips: 3188 (train + val: 256 x 256)
  - for class: 1
  - augmentation applied:  26489
  - num of black small chips removed:  978
  - num of small chips containing clouds: 19
  - INFO:root:saved: 28640 train chips
  - INFO:root:saved: 1037 test chips




INFO:root:Max chips per resolution: 4288 
INFO:root:Tot Box: 79025
INFO:root:Chips: 2859
for class: 1
augmentation applied:  22720
num of black small chips removed:  978
num of small chips containing clouds: 19
INFO:root:saved: 24640 train chips
INFO:root:saved: 939 test chips