# Set-up on guillimin

If you have access of guillimin cluster, create a new session and follow the instructions

## Softwares access

Follow the instructions from [here](https://github.com/villeneuvelab/documentation/wiki/Guillimin-neuroimaging-softwares)

## Get the data

First, you have to set up a directory to do the tutorial, get the data and create a working_dir

```
$ cd /gs/scratch/<username>
$ mkdir tutorial_pet
$ cd tutorial_pet
$ cp -R /sf1/project/yai-974-aa/users/cbedetti/pet_tutorial/data .
$ mkdir working_dir
$ cd working_dir
```

You can look into the data directory

```
$ ls ../data/suj01/
PreventAD_963665_NAV_4D.mnc  PreventAD_963665_YNGVI00
```

- `PreventAD_963665_NAV_4D.mnc`: pet data
- `PreventAD_963665_YNGVI00`: freesurfer pipeline of the subject

# Minc to NiFTI conversion

Your data needs to be convert to NiFTI format.

```
mnc2nii -nii -short ../data/suj01/PreventAD_963665_NAV_4D.mnc PreventAD_963665_NAV_4D.nii
gzip PreventAD_963665_NAV_4D.nii
```

Your image should be around ~30Mo

```
$ ls -lh
total 29M
-rw-r--r-- 1 cbedetti mzp-974-02 29M Jun  6 14:31 PreventAD_963665_NAV_4D.nii.gz
```

You can view it with freeview: `freeview PreventAD_963665_NAV_4D.nii.gz` (change the max value to 500).

Play with the viewer. How many frames there is ? What can we say about the image ?

# Smoothing

In this step, the pet images are smoothed with a gaussian kernel (fwhm=6)

```
$ fslmaths PreventAD_963665_NAV_4D.nii.gz -kernel gauss 2.548 -fmean PreventAD_963665_NAV_4D_smooth.nii.gz
$ fslmaths PreventAD_963665_NAV_4D_smooth.nii.gz -Tmean PreventAD_963665_NAV_3D_smooth.nii.gz
```

It's important to look at your data. The more the better. Open `PreventAD_963665_NAV_4D_smooth.nii.gz` and/or `PreventAD_963665_NAV_3D_smooth.nii.gz` to check if his step has been done properly.

# Anat registration

```
$ mri_convert -i ../data/suj01/PreventAD_963665_YNGVI00/mri/T1.mgz -o PreventAD_963665_T1w.nii
$ gzip -d PreventAD_963665_NAV_3D_smooth.nii.gz
```

