The sensitivity of MeerKAT necessitates the use of wide-field imaging. In CASA, this is achieved by using `gridder='widefield'`. There are several further options available to control the algorithm:

```
gridder             = 'widefield'       #  Gridding options (standard, wproject,
                                        #   widefield, mosaic, awproject)
     wprojplanes    =        128        #  Number of distinct w-values for
                                        #   convolution functions
     facets         =          1        #  Number of facets on a side
     vptable        =         ''        #  Name of Voltage Pattern table
     pblimit        =        0.0        #  >PB gain level at which to cut off
                                        #   normalizations
```

Wide-field imaging is a computationally expensive process, with the cost of computing roughly scaling with the number of `wprojplanes`. Therefore, its important to use only as many `wprojplanes` as required, to reduce the imaging time while producing good wide-field images. 

``