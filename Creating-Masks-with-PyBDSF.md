Using masks during imaging can ensure that sky-models contain real sources (not noise peaks), and limits CLEAN's search areas which arguably makes the each minor cycle run faster. 

There are two ways to do masking -- threshold masking, or using a source finder. 

This page outlines how to create masks using the PyBDSF source finder. 

## Image-based Mask
### Making the PYBDSF Gaussian Model Image
* Run PYBDFS's `process_image` to do source finding on your initial image called `I`, for example: 
```
process_image(filename='I', thresh_isl=10.0, thresh_pix=10.0)
```
* Use PYBDFS's `show_fit` to check the quality of the source finding. The Gaussian fits should not include any contributions from spurious emission, e.g., PSF sidelobes. Rerun `process_image` to tune the source finding process. 
* Run `export_image` to export the Gaussian model: 
```
export_image(filename='A', img_format='casa', img_type='gaus_model')
```
* The image `A` contains the Gaussian model islands, and is not a suitable CASA mask yet.

### Converting the PYBDFS Gaussian Model to a CASA Mask
Now you need to convert the image `A` into a CASA mask. 
* Use CASA's image analysis toolbox to make a mask: 
```
ia.open('A')
ia.calcmask('A > 1e-10', name='A.tmp')
ia.done()
```
* This has created a _mask_ `A.tmp` in `A`. 
* Now we need to match `A.tmp` with the coordinates/shape/header of our original image `I`. The mask needs to match the output image metadata exactly for it to work with CASA tasks like `TCLEAN`.
```
makemask(mode='copy', inpimage='A', 
  inpmask='A:A.tmp', 
  output='I:A.tmp')
')
```
* Now this mask can be pulled out as an external image to be used in `TCLEAN`:
```
makemask(mode='copy', inpimage='I',
  inpmask='I:A.tmp',
  output='A.mask')
```
* `A.mask` can be used in CLEAN: `tclean(..., usemask='user', mask='A.mask', ...)`.

## Combining Masks
Suppose you've created two masks, `A` and `B` that you'd like to combine. This can be done as follows. 

* Use the `ia` toolbox to combine the masks. 
```
ia.open('A')
ia.calcmask('A > 0 || B > 0', name='C')
ia.done()
```
* This has created a mask in `A` called `C`. You need to be careful to manage any pre-existing masks in `A` to avoid weird unions/combinations. It's good practice to use `makemask` with `mode='list'` to check which masks are in `A`, and to remove them (if needed) using `makemask` with `mode='delete'`.
* Note that `||` indicates logical _OR_. CASA uses [LEL Expressions](https://casa.nrao.edu/casadocs-devel/stable/image-analysis/lel-expressions) expressions to parse logical operations.
* Create a standalone mask `C` using `makemask`:
```
makemask(mode='copy', inpimage='A', inpmask='A:C', output='C')
```