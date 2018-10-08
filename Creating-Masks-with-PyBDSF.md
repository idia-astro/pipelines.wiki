Image masking is an excellent way to steer the _selfcal_ process. Using masks during imaging can ensure that sky-models contain real sources (not noise peaks), and limits CLEAN's search areas which arguably makes the each minor cycle run faster. 

There are two ways to do masking -- threshold masking, or using a source finder. 

This page outlines how to create masks using the PyBDSF source finder. 

## Image-based Mask
### Making the PYBDSF Gaussian Model Image
* Run PYBDFS's `process_image` to do source finding. 
* Use PYBDFS's `show_fit` to check the quality of the source finding. The Gaussian fits should not include any contributions from spurious emission, e.g., PSF sidelobes. Rerun `process_image` to tune the source finding process. 
* Run `export_image` to export the Gaussian model: `export_image(filename='gaussianfit.pyg', img_format='casa', img_type='gaus_model')
* The image _ gaussianfit.pyg_ contains the Gaussian model islands, and is not a suitable CASA mask yet.

### Converting the PYBDFS Gaussian Model to a CASA Mask
Now you need to convert the image _ gaussianfit.pyg_ into a CASA mask. 
* Use CASA's image analysis toolbox to make a mask: 
```
ia.calcmask('gaussianfit.pyg > 1e-10', name='gaussianfit.pyg.tmp')
```
* This has created 