UNDER CONSTRUCTION

The tutorial dataset can be downloaded from DataverseNL: https://doi.org/10.34894/TLGJCM.

## Download the template map

We will use an EM map of the human 80S ribosome, [EMD-2938](https://www.emdataresource.org/EMD-2938), for this tutorial. Follow the link and go to the 'Download' page to get the file `emd_2938.map.gz`. We now need to unzip the structure, which on Linux systems can be done with:

```
gzip -dk emd_2938.map.gz
```

Secondly, we need to make a softlink to this file with an .mrc extension instead of .map, as the underlying filetype is actually .mrc, and we don't check for other filetypes:

```
ln -s emd_2938.map emd_2938.mrc
```

## Generate template and mask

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
pytom_create_template.py -i ~/Downloads/emd_2938.mrc -o templates/emd_2938_ctf.mrc --output-voxel-size-angstrom 13.79 --center --ctf-correction -z 3.5 -a 0.08 -v 200 --Cs 2.7 --cut-after-first-zero -b 40 --low-pass 40
```

We convolute the template with a single CTF at this point of the tutorial and use it on all the tomograms (even though each tilt-series will have slightly different defocus values). As we also cut the CTF after the first zero crossing and apply a low pass filter to 40A we are anyway not looking to match all the available signal in the tomogram. For large objects (such as ribosomes) we have plenty of signal for sensitive detection at these resolutions, and by filtering we also prevent bias.

Secondly, we need a mask with the same box size as the template and a radius that fully encompasses our ribosome structure. The diameter of a ribosome is roughly 300A, which means we need at least (300A / 13.79A =) 22 pixels to cover the ribosome. With some overhang we extend it to 24 pixels diameter, and therefore set the mask radius (`--radius`) to 12 pixels. The mask will also need a smooth fall-off to prevent aliasing artifacts, which we set with `--sigma`:

```
pytom_create_mask.py -o templates/mask_12px.mrc --box-size 40 --radius 12 --sigma 0.5 --voxel-size 13.79
```

The `--voxel-size` is not really required for the mask, but in case you want to open the mask and template in ChimeraX (or napari) they are automatically scaled to the right size. If you have ChimeraX/napari/3dmod available its anyway a good idea to open the mask and template at this point to get a feel for the data. The mask should always be 1 in the center and 0 outside with a smooth fall-off. The template should have contrast matching your tomogram (i.e. black if the tomogram has black objects, and white vice versa).

