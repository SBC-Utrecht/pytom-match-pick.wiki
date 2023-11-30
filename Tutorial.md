# TUTORIAL IS UNDER CONSTRUCTION

In this tutorial we are going to use template matching to detect human 80S ribosomes using only the large ribosomal subunit (60S). As the tutorial dataset imaged isolated ER-derived vesicles with a 200 keV microscope, and the ice layer thickness is on the order of ~180 nm, the contrast is quite good and therefore we are only using the 60S subunit to make it more challenging. This also allows us to demonstrate some optimizations that can be made to maximize correlation. As a side note, using [baited reconstruction](https://elifesciences.org/reviewed-preprints/90486) can also be a good way to prevent bias in the template search. 

## Preparing the dataset and template

The tutorial dataset can be downloaded from DataverseNL: https://doi.org/10.34894/TLGJCM. The tomograms were generated from a small subset of [EMPIAR-11751](https://www.ebi.ac.uk/empiar/EMPIAR-11751/). A quick overview of the preprocessing workflow: (1) MotionCor2 was used to correct the motion in raw movie frames, (2) ctfplotter from IMOD was used to estimate defocus values, (3) ctfphaseflip from IMOD was used to do strip-based phaseflipping, and (4) AreTomo was used to reconstructing weighted-back-projected tomograms with 5x5 local patches. Besides the tomograms (in MRC format), we provide for each tomogram a `.rawtlt` file with tilt angles, a `_dose.txt` file with accumulated dose per frame, and a `.defocus` file with per tilt defocus values.

We will use a PDB model of the human 80S ribosome for this tutorial, [6qzp](https://www.rcsb.org/structure/6QZP). To prepare the structure, first download the `.cif` file from the PDB. Then, the structure can be opened in ChimeraX and with the following command in the ChimeraX command line, a simple electrostatic potential model of the 60S large ribosomal subunit can be generated: 

```molmap #1/L? 5 gridSpacing 1.724```.

This means we sample the map on a 1.724A grid (which corresponds to the tilt-series of this dataset) and at a resolution of 5A. `#1/L?` selects only chains starting with L from loaded model 1. Afterwards save the generated potential as an .mrc file, for example `6qzp_60S.mrc`.

Also generate a model of the full 80S ribosome:

```molmap #1 5 gridSpacing 1.724```.

Save this model as 6qzp_80S.mrc.

Finally, we assume the following folder structure for this tutorial, with the current working directory `tm_tutorial` :

```
tm_tutorial/
+- dataset/
¦  +- tomo200528_100.mrc
¦  +- tomo200528_100.rawtlt
¦  +- tomo200528_100.defocus
¦  +- tomo200528_100_dose.txt
¦  +- tomo200528_101.mrc
¦  +- ...
+- templates/
¦  +- 6qzp_60S.mrc
¦  +- 6qzp_80S.mrc
+- results_80S/
+- results_simple/
+- results_full/
```

# Matching the 80S ribosome with a binary wedge and simple CTF

This section corresponds to the base method where the template is prepared by convolution with a single CTF and is adjusted with a binary wedge during the template matching run.

## Preparing the template and mask

Now we can generate a template for the template matching run:

```
pytom_create_template.py \
 -i templates/6qzp_80S.mrc \
 -o templates/80S_ctf.mrc \
 --input-voxel-size 1.724 \
 --output-voxel-size-angstrom 13.79 \
 --center \
 --ctf-correction \
 -z 3 \
 -a 0.08 \
 -v 200 \
 --Cs 2.7 \
 --cut-after-first-zero \
 --flip-phase \
 --invert \
 -b 80
```

We convolute the template with a single CTF at this point of the tutorial and use it on all the tomograms (even though each tilt-series will have slightly different defocus values). As we also cut the CTF after the first zero crossing and apply a low pass filter to 40A we are anyway not looking to match all the available signal in the tomogram. For large objects (such as ribosomes) we have plenty of signal for sensitive detection at these resolutions, and by filtering we also prevent bias.

Secondly, we need a mask with the same box size as the template and a radius that fully encompasses our ribosome structure. The diameter of a ribosome is roughly 300A, which means we need at least (300A / 13.79A =) 22 pixels to cover the ribosome. With some overhang we extend it to 24 pixels diameter, and therefore set the mask radius (`--radius`) to 12 pixels. The mask will also need a smooth fall-off to prevent aliasing artifacts, which we set with `--sigma`:

```
pytom_create_mask.py \
 -b 80 \
 -o templates/mask.mrc \
 --voxel-size 13.79 \
 -r 12 \
 -s 1
```

The `--voxel-size` is not really required for the mask, but in case you want to open the mask and template in ChimeraX (or napari) they are automatically scaled to the right size. If you have ChimeraX/napari/3dmod available its anyway a good idea to open the mask and template at this point to get a feel for the data. The mask should always be 1 in the center and 0 outside with a smooth fall-off. The template should have contrast matching your tomogram (i.e. black if the tomogram has black objects, and white vice versa).

## Running template matching

```
pytom_match_template.py \ 
 -t templates/80S_ctf.mrc \
 -m templates/mask.mrc \
 -v dataset/tomo200528_100.mrc \
 -d results_80S/ \
 -a dataset/tomo200528_100.rawtlt \
 --angular-search 7.00 \
 --voxel-size 13.79 \
 --low-pass 40 \
 -g 0 1 2 3
```

To visualize the results it can be very informative to open the tomogram and score map side-by-side in Napari. Which looks something like this:

| Slice 81 of dataset/tomo200528_100.mrc |  Slice 81 of results_80S/tomo200528_100_scores.mrc |
:---------------------------------------:|:---------------------------------------------------:
<img src="https://github.com/SBC-Utrecht/pytom-template-matching-gpu/assets/58044494/ec277687-960a-4171-9a26-903bcfc91a1f" width="400"> | <img src="https://github.com/SBC-Utrecht/pytom-template-matching-gpu/assets/58044494/6c039465-505f-4eb6-933a-6d84c5ef43d9" width="400">

Then we calculate the receiver operator curve (ROC) to estimate true positives using `pytom_estimate_roc.py`:

# Matching the 60S ribosome with a binary wedge and simple CTF

This section corresponds to the base method where the template is prepared by convolution with a single CTF and is adjusted with a binary wedge during the template matching run.

## Preparing the template and mask

Now we can generate a template for the template matching run:

```
pytom_create_template.py \
 -i templates/6qzp_60S.mrc \
 -o templates/60S_ctf.mrc \
 --input-voxel-size 1.724 \
 --output-voxel-size-angstrom 13.79 \
 --center \
 --ctf-correction \
 -z 3 \
 -a 0.08 \
 -v 200 \
 --Cs 2.7 \
 --cut-after-first-zero \
 --flip-phase \
 --invert \
 -b 80
```

We convolute the template with a single CTF at this point of the tutorial and use it on all the tomograms (even though each tilt-series will have slightly different defocus values). As we also cut the CTF after the first zero crossing and apply a low pass filter to 40A we are anyway not looking to match all the available signal in the tomogram. For large objects (such as ribosomes) we have plenty of signal for sensitive detection at these resolutions, and by filtering we also prevent bias.

We will use the same mask as we created in the first part, i.e. `templates/mask.mrc`.

## Running template matching

```
pytom_match_template.py \ 
 -t templates/60S_ctf.mrc \
 -m templates/mask.mrc \
 -v dataset/tomo200528_100.mrc \
 -d results_simple/ \
 -a dataset/tomo200528_100.rawtlt \
 --angular-search 7.00 \
 --voxel-size 13.79 \
 --low-pass 40 \
 -g 0 1 2 3
```


# Enabling per-tilt-weighting and the whitening filter

This is an extended method, that requires some more user data but also gives better results. 

Firstly, once you pass a .tlt/.rawtlt file for the tilt-angles in `pytom_match_template.py`, you can enable `--per-tilt-weighting`. 

- only running with `--per-tilt-weighting` will create a fanned wedge where each tilt is scaled by `cos(tilt_angle)`
- providing a dose accumulation file .txt file will apply an exposure dependent Gaussian to each tilt 
- providing a .defocus (IMOD file) or a .txt file with defocus values will model a CTF per tilt image (**Don't apply a CTF to the template beforehand!**)

Secondly, we will also enable spectrum whitening here. For this we do not need to provide any additional data, and it can also be used when only modelling a binary wedge. It should sharpen the correlation peaks by downweighing the low spatial frequencies and focusing more strongly on the high spatial frequencies.

## Preparing the template and mask

The template is prepared before the template matching run by only scaling to the correct pixel size and adjusting to the correct contrast.

```
pytom_create_template.py \
 -i ~/structures/em_maps/emd_2938.mrc \
 -o templates/emd_2938.mrc \
 --input-voxel-size 1.1 \
 --output-voxel-size-angstrom 13.79 \
 --center \
 -b 80 \
 --invert
```

For the mask we use the same one we made before, `template/mask.mrc`.

## Running matching

```
pytom_match_template.py \
 -t templates/emd_2938.mrc \
 -m templates/mask.mrc \
 -v dataset/tomo200528_100.mrc \
 -d results_full/ \
 -a dataset/tomo200528_100.rawtlt \
 --angular-search 7.00 \
 --voxel-size 13.79 \
 --low-pass 40 \
 --per-tilt-weighting \
 --dose-accumulation dataset/tomo200528_100_dose.txt \
 --defocus-file dataset/tomo200528_100.defocus \
 --amplitude-contrast 0.08 \
 --spherical-abberation 2.7 \
 --voltage 200 \
 --spectral-whitening \
 -g 0 1 2 3
```

