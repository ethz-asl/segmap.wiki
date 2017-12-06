This page presents how the different parameters influence the *SegMatch* performances and provide ideas on how to select adequate values for obtaining the best results in your own applications. For each relevant parameter, we included a link to where this value can be set in the configuration file.

### General

The [radius of the local map](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L53) is critical as it limits the number of local segments which can be used for localization. However, with the current batch segmentation implementation (more to come..) larger radii highly increase the computational power required by the segmentation step. In our experiments and for the KITTI dataset, we noted that a radius between 40 and 60 meters which yields in average between 30 and 40 local segments, resulted in good localization performances.

When creating the target segment map online, we remove duplicate segments by ensuring that no pair of segments have their centroid closer than a [minimum centroid distance](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L60). This step is crucial as is considerably minimizes ambiguity in the geometric verification step.

### Segmentation
The [voxel grid resolution](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L13) and the [Euclidean region growing search radius](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L75) will influence the segmentation process, whether it will over or under segment. If you get too few segments, you should consider reducing the growing search radius and verify that the ground is correctly removed. For the demonstrations based on the KITTI dataset, this is performed by filtering points based on height ([see here](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/input_filters_outdoor.yaml#L7)). In order to further filter measurement noise, one can consider increasing the [minimum number of point for activating a voxel](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L14). Finally, we also use a curvature-based region growing segmenter for which we will add a demonstration shortly ([see here](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L65)).

### Description

Currently, the eigen value-based descriptor does not require any parametrization.

### Retrieval

Retrieval is parametrized by the [number of nearest neighbors](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L86) to search for and on the [feature space dimension](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L87). For the latter, this should be 7, the dimension of the eigen value-based descriptor.

When using a random forest to refine the correspondence candidates (i.e. [enable two stage retrival](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L88) is true) one can adjust the [threshold on the random forest output](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L85). 

In general, having more correspondence candidates increases the chances to localize in a map but increase the computing needed by the subsequent geometric verification step as it needs to be more conservative.

### Geometric verification

The geometric verification step is driven by two parameters. First, the [resolution](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L98) represents the maximum distance in meters for considering two correspondences (matches) as consistent. Then, we require a minimum number of these correspondences to be alltogether pair-wise consistent. This is represented by the minimum cluster size [minimum cluster size](https://github.com/ethz-asl/segmatch/blob/master/laser_mapper/launch/kitti/kitti_localization.yaml#L99). In order to reduce the potential occurrence of false localizations, one can either reduce the local map radius, reduce the maximum distance for consistency, or increase the minimum cluster size. In general, localizations based on higher number of consistent correspondences yield more accurate results. 

This page will be updated as we add new features to the repository. More to come! :)