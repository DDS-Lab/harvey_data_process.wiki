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