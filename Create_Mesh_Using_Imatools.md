# Create volumetric mesh using imatools and Meshtools3d 

This will be achieved by using the `imatools/segmentation_tools.py` 
and the `imatools/m3d_parfile.py` scripts.

## Prerequisites 
Install Meshtools3d.
Create the envorinment for imatools.

## Starting point
You need a 3D image and a segmentation. We will turn the segmentation into a mesh. 

## Instructions 
Create a parameter file
```shell
python imatools/m3d_parfile.py new -f /path/to/output.par [-t /path/to/template.par] [-json] 
```
you can set any and all of the parameters individually.


Convert segementation to INR format: 
```shell
python imatools/segmentation_tools.py inr -in /path/to/image.nii -out output_name
```

Use Meshtools3d to create the mesh using your parameter file: 
```shell
meshtools3d -f /path/to/parameter.par [OPTIONS]
```


