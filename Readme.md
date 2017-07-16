## The Practice of UjiIndoorLoc Dataset

Abstract    
---
This repository try to build the model that can solve the indoor location problem. The dataset are downloaded from [Kaggle](https://www.kaggle.com/giantuji/UjiIndoorLoc). SVM, random forest, gradient boosting tree and DNN are adopted in this program. For the comparision, the random forest is the fastest and most powerful model for this problem. 

Result
---

|Model type|SVM|Random forest|Gradient boosting tree|DNN|
|---|---|---|---|---|
|Error value|30000|20000|50000|200000|

Notice
---
The code might not be accepted by Kaggle submission mechanism since it use some deep learning model. (For example, tensorlayer) What's more, the version of python is 2.7 while the 3+ version are accepted on the platform.    