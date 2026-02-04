# Stack-DHUpred

# Introduction
This repository provides the complete development workflow of **Stack-DHUpred**, a machine learning–based ensemble computational framework for identifying **RNA dihydrouridine (D or DHU) modification sites**.
The project covers dataset construction, feature encoding, ensemble model training, validation, and performance evaluation using multiple statistical and machine learning metrics.

For a detailed description of the methodology and results, please refer to the following publication:
"Harun-Or-Roshid M, Maeda K, Phan LT, Manavalan B, Kurata H. Stack-DHUpred: Advancing the accuracy of dihydrouridine modification sites detection via stacking approach. Computers in Biology and Medicine. 2023/12/26. 2023;169: 107848. doi:10.1016/j.compbiomed.2023.107848."

# Develoepment environment
 >python 3.8.8  
 >anaconda 4.11.0  
 >pandas 1.2.5  
 >numpy 1.20.3  
 >scikit-learn 1.1.2  
 >lightgbm 3.2.1  
 >xgboost  1.4.2  

# Execution
# 1 Setting directories
Users must keep the directory structure

# 2 Construction of dataset and ESPF
Before simulation, users build dataset files for cross validataion and independent test:
>sh data_prep.sh  
  
# 3 Baseline model
Encoding: DNC TNC RCKmer ENAC binary CKSNAP NCP ANF EIIP PseEIIP PSTNPss W2V  
Machine learning: RF SVM XGB LGBM NB KN  
## 3-1 Training and testing of baseline models  
$cd program/network  
$sh main.sh  
(ml_train_test_D.py) 

## 3-2 Prediction performance visualization
To see the prediction results, users must set the input parameters in analysis.py.    
$cd program  
$python analysis.py  

# 4 Combination of selected baseline models
To make a combined model, users must set the input parameters in ml_fusion_D.py.  
$cd program/network  
$ml_fusion_D.py  
The final prediction results by the combined model is saved in /data/result/combine.csv

# References on RNA encodings
https://ilearn.erc.monash.edu/  

# History
from py31/pred_ml_D directory in kurata14, base environment

