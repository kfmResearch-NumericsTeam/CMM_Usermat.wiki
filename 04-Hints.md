The following section summarize some practial tips if you struggle with the CMM-Usermat.

## Convergence Difficulties

Unable to converge.  Convergence Failure.  Failure to Converge.  Never nice words to see when you are trying to get your simulation done.  

If you’ve encountered convergence failures while running nonlinear structural analyses in ANSYS Workbench Mechanical, this two part series is for you.  What is a convergence failure?  In a nutshell it means that there is too much imbalance in the system.  The calculated reaction forces do not match the applied loads and even though the program tries hard to make changes to overcome the imbalances, it hasn’t been able to do so and stops.  If we look at the Force residuals under Solution Information, we will see that the solver has been unable to get the force convergence residual, or imbalance force, to drop below the current criterion. The solver is out of options to keep trying, the solution stops and we get an error message.

Now what? Why we have divergence? How can we identify where the problem is?

### Source of convergence difficulties
The reasion of convergence difficulties can be very complex and hard to identify. Usually there are three types of non-convergence:

1. **Element shape distortion:** With high deformation (NLGEOM), node locations are updated with deflections. The element shapes changes accordingly and the new element shape no longer is acceptable. A error message "Error in element formulation" occurs.
2. **Contact status:** The contact status changes endlessly (aka "chattering"). That means that the contact elements repetely closed and open in a endelss loop and Internal contact algorithm doesn't recognize the repetition. Ansys can just keep grinding away at it. 
3. **Residuals Exceeds allowable**: The calculated reaction forces are not in balance with the error norm. The convergence depends on the quality of each new estimate of the stiffness matrix. An unbalanced for can occur in the mechanical model when, a a brittle stress-strain relationship for concrete (beton(ii)=3) is used or a pronounced compression softening occurs (can also happend when fc,eff is not reached!)

### Locate the convergence difficulties
A general option to pinpoint the location of instability, is to use the nonlinear diagnostic tool in Ansys APDL. More details about its functionality is found in [Ansyshelp webpage](https://ansyshelp.ansys.com/account/secured?returnurl=/Views/Secured/corp/v195/ans_cmd/Hlp_C_NLDIAG.html?q=residuals).

In the following it is shown how to plot the Newton-Raphson residuals as contour plots to see where in the model the highest force imbalances are located. Often this is useful information to help us figure out what is going on so we can take corrective action.  First, be aware that we must turn on the Newton-Raphson residual plots prior to solving (use NLDIAG,NRRES,ON in the \solu).  That means you either have to turn them on and re-solve after a convergence failure, knowing that you’ll get the same failure again, or you need to clairvoyantly (or perhaps just prudently) turn on the residuals prior to attempting the initial solve. Why aren’t they on all the time, you ask?  Most likely because they slow things down just a bit and also require a bit more disk space than otherwise, although if the solution runs to completion no Newton-Raphson residual plots are saved. After the solution has stopped, the Newton-Raphson residual plots will be available under the XXX.nrxxx file in the working directory. You can now display the NR Residual Items via General Postproc -> Nonlinear Diagnostics (or use RLNSOL,NRRES,,,,FileID for a quantity plot of the residuals - it's actually the square root of the sum of the squares of the residuals in the global X, Y, and Z directions). So, the plots don’t show us direction information, but they do show where the residuals and hence the force imbalances are the largest.  

### Fix the convergence difficulties 
+++ADD the ones from https://www.epsilonfea.com/wp-content/uploads/2015/05/epsilon_convergence.pdf
Depend on the location of the highest NR Residuals (see chapter above) one of the following changes can improve the stability of the analysis:

* Changed the keyoptions for the MPC elements (or other contact elements). Use keyopt(1) = 0 (rigid link-default) or 1 (rigid beam) and keyopt(2) = 0 (direct elimination method - default) or 1 (lagrange multiplier method). Check out the following [Link](https://www.mm.bme.hu/~gyebro/files/ans_help_v182/ans_elem/Hlp_E_MPC184.htmlgooglgo) for more informations about the MPC element. 









RpSwitch on NLDIAG,NRRES,ON in the \solu command and try to solve the system. 


[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/advanced%20system%20setting.jpg">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/advanced%20system%20setting.jpg)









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
