# TUTORIAL IS UNDER CONSTRUCTION

## Download the dataset and template map

The tutorial dataset can be downloaded from DataverseNL: https://doi.org/10.34894/TLGJCM.

We will use an EM map of the human 80S ribosome, [EMD-2938](https://www.emdataresource.org/EMD-2938), for this tutorial. Follow the link and go to the 'Download' page to get the file `emd_2938.map.gz`. We now need to unzip the structure, which on Linux systems can be done with:

```
gzip -dk emd_2938.map.gz
```

Secondly, we need to make a softlink to this file with an .mrc extension instead of .map, as the underlying filetype is actually .mrc, and we don't check for other filetypes:

```
ln -s emd_2938.map emd_2938.mrc
```

# Matching with a binary wedge and simple CTF

This section corresponds to the base method where the template is prepared by convolution with a single CTF and is adjusted with a binary wedge during the template matching run.

## Preparing the template and mask

We assume the following folder structure for this tutorial, with the current working directory `tm_tutorial` :

```
tm_tutorial/
+- tomograms/
¦  +- tomo200528_100.mrc
¦  +- tomo200528_101.mrc
¦  +- ...
+- results/
+- templates/
```

Now we can generate a template for the template matching run (assuming `emd_2938.mrc` is in your `~/Downloads` folder):

```
pytom_create_template.py -i /data2/mchaillet/structures/em_maps/emd_2938.mrc -o templates/emd2938_ctf.mrc --input-voxel-size 1.1 --output-voxel-size-angstrom 13.79 --center -c -z 3 -a 0.08 -v 200 --Cs 2.7 --cut-after-first-zero -b 50
```

We convolute the template with a single CTF at this point of the tutorial and use it on all the tomograms (even though each tilt-series will have slightly different defocus values). As we also cut the CTF after the first zero crossing and apply a low pass filter to 40A we are anyway not looking to match all the available signal in the tomogram. For large objects (such as ribosomes) we have plenty of signal for sensitive detection at these resolutions, and by filtering we also prevent bias.

Secondly, we need a mask with the same box size as the template and a radius that fully encompasses our ribosome structure. The diameter of a ribosome is roughly 300A, which means we need at least (300A / 13.79A =) 22 pixels to cover the ribosome. With some overhang we extend it to 24 pixels diameter, and therefore set the mask radius (`--radius`) to 12 pixels. The mask will also need a smooth fall-off to prevent aliasing artifacts, which we set with `--sigma`:

```
pytom_create_mask.py -b 50 -o templates/mask.mrc --voxel-size 13.79 -r 12 -s 1
```

The `--voxel-size` is not really required for the mask, but in case you want to open the mask and template in ChimeraX (or napari) they are automatically scaled to the right size. If you have ChimeraX/napari/3dmod available its anyway a good idea to open the mask and template at this point to get a feel for the data. The mask should always be 1 in the center and 0 outside with a smooth fall-off. The template should have contrast matching your tomogram (i.e. black if the tomogram has black objects, and white vice versa).

## Running template matching

```
pytom_match_template.py -t templates/emd_2938_ctf.mrc -m templates/mask.mrc -v ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100.mrc -d tutorial_simple/ -a ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100.rawtlt --angular-search 7.00 --voxel-size 13.79 --low-pass 40 -g 0 1 2 3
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
pytom_create_template.py -i /data2/mchaillet/structures/em_maps/emd_2938.mrc -o templates/emd_2938.mrc --input-voxel-size 1.1 --output-voxel-size-angstrom 13.79 --center -b 50 --invert
```

For the mask we use the same one we made before, `template/mask.mrc`.

## Running matching

```
pytom_match_template.py -t templates/emd_2938_ctf.mrc -m templates/mask.mrc -v ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100.mrc -d tutorial_full/ -a ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100.rawtlt --angular-search 7.00 --voxel-size 13.79 --low-pass 40 --per-tilt-weighting --dose-accumulation ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100_dose.txt --defocus-file ../HEKFWT_27-7-20E/cryocare/tomograms/tutorial/tomo200528_100.defocus --amplitude-contrast 0.08 --spherical-abberation 2.7 --voltage 200 --spectral-whitening -g 0 1 2 3
```

