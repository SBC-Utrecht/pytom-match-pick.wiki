This page describes the general usage of the software.

## Overview

Features in a tomogram that resemble a structural 'template' can be localized in an automated fashion using 'template matching'. In this approach a 3D template is correlated with a given tomogram. In this procedure the different possible rotations and translations are sampled exhaustively using the algorithm described in [Förster et al. (2010)](http://dx.doi.org/10.1016/S0076-6879(10)83011-3).

## Template matching workflow

Using template matching in this software consists of the following steps:

1. Creating a template and mask
2. Running template matching on a tomogram
3. Extracting particles based on statistics
4. Merging the dataset for export to other software