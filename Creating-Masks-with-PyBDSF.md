Image masking is an excellent way to steer the _selfcal_ process. Using masks during imaging can ensure that sky-models contain real sources (not noise peaks), and limits CLEAN's search areas which arguably makes the each minor cycle run faster. 

There are two ways to do masking -- threshold masking, or using a source finder. 

This page outlines how to create masks using the PyBDSF source finder. 

## Image-based Mask
* Run PYBDFS's `process_image` to do source finding. 
* Use PYBDFS's `show_fit` to check the quality of the source finding. The Gaussian fits should not include any contributions from spurious emission, e.g., PSF sidelobes. 
  ** Rerun `process_image` to tune the source finding process. 
* Run `export_image` to export the Gaussian model: `export_image(filename='gaussianfit.pyg', img_format='casa', img_type='gaus_model')