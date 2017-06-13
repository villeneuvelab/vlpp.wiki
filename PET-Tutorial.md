In this tutorial, commands will be given to you to execute on the server. These commands begin with the `$` sign. You should type what comes after the `$` sign.

# Setup on guillimin

### Softwares access

Follow the instructions from [here](https://github.com/villeneuvelab/documentation/wiki/Guillimin-neuroimaging-softwares)

### Get the data

First, you have to setup a directory to do the tutorial, get the data and create a working_dir

```
$ cd /gs/scratch/<username>
$ mkdir tep_tutorial
$ cd tep_tutorial
$ cp -R /sf1/project/yai-974-aa/users/cbedetti/tep_tutorial/* .
$ mkdir working_dir
$ cd working_dir
```

You can look into the data directory

```
$ ls ../data/suj01/
PreventAD_8d9NBv_NAV_4D.mnc  PreventAD_8d9NBv_YNGVI00
```

- `PreventAD_8d9NBv_NAV_4D.mnc`: TEP data
- `PreventAD_8d9NBv_YNGVI00`: freesurfer pipeline of the subject

# Minc to NIfTI conversion

The data needs to be convert to the NIfTI format to be handle by softwares like SPM

```
$ mnc2nii -nii -short ../data/suj01/PreventAD_8d9NBv_NAV_4D.mnc PreventAD_8d9NBv_NAV_4D.nii
$ gzip PreventAD_8d9NBv_NAV_4D.nii
$ fslmaths PreventAD_8d9NBv_NAV_4D.nii.gz -nan PreventAD_8d9NBv_NAV_4D.nii.gz
```

Ignore the warning message, your image should be around ~30Mo

```
$ ls -lh
total 29M
-rw-r--r-- 1 cbedetti yai-974-01 29M Jun  5 14:31 PreventAD_8d9NBv_NAV_4D.nii.gz
```

You can view it with freeview: `$ freeview PreventAD_8d9NBv_NAV_4D.nii.gz &` (change the max value to 500)

Play with the viewer. How many frames there is ? What can we say about the image ?

[If you want to know more about freeview](https://surfer.nmr.mgh.harvard.edu/fswiki/FreeviewGuide/FreeviewGeneralUsage)

# Smoothing

In this step, we will do two things:

- smooth the image with a gaussian kernel (fwhm=6)
- compute the mean over time from the 4D image

```
$ fslmaths PreventAD_8d9NBv_NAV_4D.nii.gz -kernel gauss 2.548 -fmean PreventAD_8d9NBv_NAV_4D_smooth.nii.gz
$ fslmaths PreventAD_8d9NBv_NAV_4D_smooth.nii.gz -Tmean PreventAD_8d9NBv_NAV_3D_smooth.nii.gz
```
The first command could take several minutes.

It's important to look at your data. The more the better. Open `PreventAD_8d9NBv_NAV_4D_smooth.nii.gz` and/or `PreventAD_8d9NBv_NAV_3D_smooth.nii.gz` to check if these steps have been done properly.

![3d smooth image with freeview](https://github.com/villeneuvelab/vlpp/blob/master/doc/wiki/tuto/smoothing.jpg)

# TEP registration to the anatomical image

This step transform TEP data from the TEP-space to the freesurfer-space.

```
$ mri_convert -i ../data/suj01/PreventAD_8d9NBv_YNGVI00/mri/T1.mgz -o PreventAD_8d9NBv_T1w.nii
$ gzip -d PreventAD_8d9NBv_NAV_3D_smooth.nii.gz
$ cp ../scripts/suj01/coregister.m .
$ matlab -nodisplay < coregister.m
$ gzip PreventAD_8d9NBv_T1w.nii
$ gzip rPreventAD_8d9NBv_NAV_3D_smooth.nii
$ fslmaths rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz -nan rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz
```

The matlab command could last several minutes.

Open the T1w image and the registered TEP image in the same viewer (`$ freeview PreventAD_8d9NBv_T1w.nii.gz rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz &`). Select the colormap "GE Color" for the registered TEP image. Play with the opacity to check the registration quality.

![3d registration image with freeview](https://github.com/villeneuvelab/vlpp/blob/master/doc/wiki/tuto/registration.jpg)

### Aparc_aseg atlas

Now that the TEP image is in the freesurfer-space, it is possible to use freesurfer atlases.

```
$ mri_convert -i ../data/suj01/PreventAD_8d9NBv_YNGVI00/mri/aparc+aseg.mgz -o PreventAD_8d9NBv_atlas.nii.gz
$ freeview rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz PreventAD_8d9NBv_atlas.nii.gz:colormap=lut
```

Play with opacity. Locate the indexes of the left and right cerebellum cortex.

![3d atlas image with freeview](https://github.com/villeneuvelab/vlpp/blob/master/doc/wiki/tuto/atlas.jpg)

# Standardized Uptake Value ratio (SUVr)

SUVr is the ratio of the SUV from two different regions within the same TEP image. In this example, we will use the cerebellum cortex as the reference region. We first need to create a mask of this region from the freesurfer atlas, then compute the SUV average inside this region and finally divide the TEP image by the average.

### Mask and average computation

```
$ fslmaths PreventAD_8d9NBv_atlas.nii.gz -thr 8 -uthr 8 -bin left-cerebellum-cortex.nii.gz
$ fslmaths PreventAD_8d9NBv_atlas.nii.gz -thr 47 -uthr 47 -bin right-cerebellum-cortex.nii.gz
$ fslmaths left-cerebellum-cortex.nii.gz -add right-cerebellum-cortex.nii.gz -bin PreventAD_8d9NBv_cerebellum-cortex.nii.gz
$ fslmeants -i rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz -m PreventAD_8d9NBv_cerebellum-cortex.nii.gz -o average_uptake_cerebellum-cortex.txt
```

Check the cerebellum cortex mask, open it on top of your registered TEP image.

### SUVr computation

```
$ cat average_uptake_cerebellum-cortex.txt
$ fslmaths rPreventAD_8d9NBv_NAV_3D_smooth.nii.gz -div <value> rPreventAD_8d9NBv_NAV_3D_smooth_suvr.nii.gz
```

The first command print the average uptake of the cerebellum cortex. In the second command, you need to replace `<value>` by this average, it should be around `31.37`.

Open the SUVr image on top of the T1w like in the TEP registration step.

### ROIs summary computation

```
$ mri_segstats --ctab-default --excludeid 0 --i rPreventAD_8d9NBv_NAV_3D_smooth_suvr.nii.gz --seg PreventAD_8d9NBv_atlas.nii.gz --sum summary_suvr.stats
```

The mri_segstats command could last several minutes.