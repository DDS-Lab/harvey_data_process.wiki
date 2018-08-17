# **Disclaimer**

This repository is modified from the code for the [ the DIUx xView Detection Challenge](https://github.com/DIUx-xView). The paper is available [here](https://arxiv.org/abs/1802.07856). 

This repository is created for [Automatic Damage Annotation on Post-Hurricane Satellite Imagery](https://dds-lab.github.io/disaster-damage-detection/), one of three [projects](https://escience.washington.edu/2018-data-science-for-social-good-projects/) from the 2018 Data Science for Social Good summer fellowship at the University of Washington eScience Institute. 


# Introduction

Two object detection algorithms, [Single Shot Multibox Detector](https://arxiv.org/abs/1512.02325) and [Faster R-CNN](https://arxiv.org/abs/1506.01497) were applied to satellite imagery for hurricane Harvey provided by [DigitalGlobe Open Data Program](https://www.digitalglobe.com/opendata) and crowd-sourced damaged buildings labels provided by [Tomnod](https://www.tomnod.com/). Our team built dataset for damaged building object detection by placing bounding boxes for damaged buildings whose locations are labelled by Tomnod. For more information about dataset creation, please visit [our website](https://dds-lab.github.io/disaster-damage-detection/data-collecting/). 

We used[tensorflow object detection API](https://github.com/tensorflow/models) to run SSD and Faster R-CNN. We used a baseline model provided by [xView Challenge](https://github.com/DIUx-xView/) as pre-trained model for SSD. This repository contains code performs data processing training, specifically, 1) image chipping, 2) bounding box visualization, 3) train-test split, 4) data augmentation, 5) convert imagery and labels into TFrecord, 6) inference, 7) scoring, 8) cloud removal, 9) black region removal, etc. See [here](https://github.com/DDS-Lab/harvey_data_process/wiki/Workflow). We fed the data into SSD and Faster R-CNN and predicted the bounding boxes for damaged and non-damaged buildings. 







# Reference:

- Object Detection Baselines in Overhead Imagery with DIUx xView: https://medium.com/@dariusl/object-detection-baselines-in-overhead-imagery-with-diux-xview-c39b1852f24f


