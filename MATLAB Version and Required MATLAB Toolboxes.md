The package was originally developed in MATLAB version 2022a and requires the following MATLAB toolboxes:

- Statistics and Machine Learning (Version 12.3)
- Optimisation (Version 9.3)

From a surrogate model perspective, the code currently effectively implements a wrapper [xiii] around the MATLAB RegressionGP class supplied with the statistics and machine learning toolbox. This class implements Gaussian process regression. Future versions will exploit the MATLAB TreeBagger class and provide a similar wrapper to implement random forest regression. The optimisation toolbox is used for minimising $-\alpha(x,\mu(x),\ \sigma(x))$, and consequently determining the next point to query. specifically, the bayesOpt package utilises the '''fmincon''' function supplied with the optimisation toolbox.
