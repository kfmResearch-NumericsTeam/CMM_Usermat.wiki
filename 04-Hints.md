The following section summarize some practial tips if you struggle with the CMM-Usermat.

## Convergence Difficulties

Unable to converge.  Convergence Failure.  Failure to Converge.  Never nice words to see when you are trying to get your simulation done.  

If you’ve encountered convergence failures while running nonlinear structural analyses in ANSYS Workbench Mechanical, this two part series is for you.  What is a convergence failure?  In a nutshell it means that there is too much imbalance in the system.  The calculated reaction forces do not match the applied loads and even though the program tries hard to make changes to overcome the imbalances, it hasn’t been able to do so and stops.  If we look at the Force residuals under Solution Information, we will see that the solver has been unable to get the force convergence residual, or imbalance force, to drop below the current criterion. The solver is out of options to keep trying, the solution stops and we get an error message.

Now what? Why we have divergence? How can we identify where the problem is?

### Source of convergence difficulties
The reasion of convergence difficulties can be very complex and hard to identify. Usually there are three types of non-convergence:

1. **Element shape distortion:** With high deformation (NLGEOM), node locations are updated with deflections. The element shapes changes accordingly and the new element shape no longer is acceptable. A error message "Error in element formulation" occurs.
2. **Contact status:** The contact status changes endlessly (aka "chattering"). That means that the contact elements repetely closed and open in a endelss loop and Internal contact algorithm doesn't recognize the repetition. Ansys can just keep grinding away at it. 
3. Residuals Exceeds allowable

A Pronounced compression softening occurs (fc,eff must not be reached!) 
A brittle stress-strain relationship for concrete (if beton(ii) = 3) is used

### How to fix convergence difficulties













-> Check if sigma_c_i-1 is significant higher then sigma_c_i
3. 

Now what?  The traditional knobs to turn are to increase the number of substeps, decrease contact stiffness if contact is involved, perhaps add more points to the plasticity curve, etc.  But what if something else is the problem?  How can we identify where the problem is?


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
