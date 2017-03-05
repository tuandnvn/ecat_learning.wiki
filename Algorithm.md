# Description of the algorithm

## LSTM

The model passes each feature vector through a linear layer before feeding each sequence into an LSTM. Each label Y_i requires a separate LSTM cell, X_i.  Depending on whether I predict each label independently and combine them for prediction, or we predict on the sum of outputs from the last layer, two variants are considered, correspondingly LSTM-I and LSTM-W.

![](https://github.com/tuandnvn/ecat_learning/blob/master/miscellaneous/lstm-tensorboard.png)

## LSTM-CRF

![Modified version of full-CRF to tree-CRF](https://github.com/tuandnvn/ecat_learning/blob/master/miscellaneous/crf_modified.png)