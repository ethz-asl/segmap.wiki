## How to train the data-driven models with the segmappy package.

First make sure that the segmappy package is installed (See [Install SegmapPy python package](https://github.com/ethz-asl/segmap#optional-install-segmappy-python-package)).

#### Train CNN model

To train the data-driven model:
```
$ source ~/segmappyenv/bin/activate
$ segmappy_train_cnn
```

Once the training has ended, the semantic layers should also be trained:
```
$ segmappy_train_semantics
```

