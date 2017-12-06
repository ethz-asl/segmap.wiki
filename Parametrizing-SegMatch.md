This page presents how the different parameters influence the *SegMatch* performances and provide ideas on how to select adequate values for obtaining the best results in your own applications. For each relevant parameter, we included a link to where this value can be set in the configuration file.

### Segmentation
The [voxel grid resolution](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L13) and the [Euclidean region growing search radius](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L75) will influence the segmentation process, whether it will over or under segment. If you get too few segments, you should consider reducing the growing search radius and verify that the ground is correctly removed. For the demonstrations based on the KITTI dataset, this is performed by filtering points based on height ([see here](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/input_filters_outdoor.yaml#L7)). In order to further filter measurement noise, one can consider increasing the [minimum number of point for activating a voxel](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L14).

### Description
### Retrieval
### Geometric verification