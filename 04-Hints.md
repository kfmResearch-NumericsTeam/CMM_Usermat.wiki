## Hints

The following section summarize some practial tips if you struggle with the CMM-Usermat.

## Why Convergence Problems occurs
From the mechanical point of view a divergence of the calculation occurs if
* a brittle stress-strain relationship for concrete (if beton(ii) = 3) is used or
* or a pronounced compressoin softening occurs (fc,eff must not be reached!)

in the case of a non-linear analysis, there may be other reasons for divergenceBut what if something else is the problem?  How can we identify where the problem is?

 if one of the following  if you use (i)  or (ii) 

## Solve Convergence Problems
* Descrease or increase the substeps/timesteps
* Increase k_riss sligthly
* Change the tolerance criterions (not recommended)
* Use the linesearch or archlength solver (instead of the Newton-Raphson solver)
* Switch of the poisson ratio
