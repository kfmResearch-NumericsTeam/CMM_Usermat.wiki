## Hints

The following section summarize some practial tips if you struggle with the CMM-Usermat.

## Why Convergence Problems occurs

Unable to converge.  Convergence Failure.  Failure to Converge.  Never nice words to see when you are trying to get your simulation done.  

From the mechanical point of view a divergence of the calculation occurs if
* a brittle stress-strain relationship for concrete (if beton(ii) = 3) is used or
* or a pronounced compressoin softening occurs (fc,eff must not be reached!)


Overcoming Convergence Difficulties in ANSYS

in the case of a non-linear analysis, there may be other reasons for divergenceBut what if something else is the problem?  How can we identify where the problem is?



Ansys commands
https://ansyshelp.ansys.com/account/secured?returnurl=/Views/Secured/corp/v195/ans_cmd/Hlp_C_NLDIAG.html?q=residuals

## Overcoming Convergence Difficulties in ANSYS
* Descrease or increase the substeps/timesteps
* Increase k_riss sligthly
* Change the tolerance criterions (not recommended)
* Use the linesearch or archlength solver (instead of the Newton-Raphson solver)
* Switch of the poisson ratio
* use the nonlinear diagnostic tool in ansys (use NLDIAG,NRRES,ON in solve -> Saves XXX:nrxxx -> plot it via RLNSOL,NRRES,,,,FileID
