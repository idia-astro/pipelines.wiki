Image masking is an excellent way to steer the _selfcal_ process. Using masks during imaging can ensure that sky-models contain real sources (not noise peaks), and limits CLEAN's search areas which arguably makes the each minor cycle run faster. 

There are two ways to do masking -- threshold masking, or using a source finder. 
The former relies on an initial image (can be a dirty image, or an image produced with a _few_ clean iterations, e.g., 10). The user sets a clip (percentage of peak/multiples of noise); below which values are blanked. 