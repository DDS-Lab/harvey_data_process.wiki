# **Disclaimer**

This repository is modified from the code for the [ the DIUx xView Detection Challenge](https://github.com/DIUx-xView). The paper is available [here](https://arxiv.org/abs/1802.07856). 

This repository is created for [Automatic Damage Annotation on Post-Hurricane Satellite Imagery](https://dds-lab.github.io/disaster-damage-detection/), one of three [projects](https://escience.washington.edu/2018-data-science-for-social-good-projects/) from the 2018 Data Science for Social Good summer fellowship at the University of Washington eScience Institute. 


# Introduction

Two object detection algorithms, [Single Shot Multibox Detector](https://arxiv.org/abs/1512.02325) and [Faster R-CNN](https://arxiv.org/abs/1506.01497) were applied to satellite imagery for hurricane Harvey provided by [DigitalGlobe Open Data Program](https://www.digitalglobe.com/opendata) and crowd-sourced damaged buildings labels provided by [Tomnod](https://www.tomnod.com/). 

Our team built dataset for damaged building object detection by placing bounding boxes for damaged buildings whose locations are labelled by Tomnod. The bounding boxes are created by incorporating two extra datasets: [Microsoft building footprints](https://github.com/Microsoft/Open-Maps/wiki/Microsoft-Building-Footprint-Release) and [Oak Ridge National Laboratory building footprints.](https://data.femadata.com/NationalDisasters/). For more information about dataset creation, please visit [our website](https://dds-lab.github.io/disaster-damage-detection/data-collecting/).



