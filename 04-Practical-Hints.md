The following section summarize some practial tips if you work with the CMM-Usermat.

## Display Results in ANSYS
If you want to crosscheck the plausbilitiy of the CMM-Usermat analysis, it is often require to have a look at the corresponding results (svar). You can do this by import the results in Matlab or (much faster) by plot the results in the Ansys GUI. Use the following commands:

01. Use the `SET` command to define the data set to be read from the results file time/substep (e.g. SET,10,1 - timestep=10, substep=1).
02. Use the `LAYER` command to specifies the element layer for wich data are to be processed (e.g. LAYER,1 - layer number to process=1).
03. Use `ETABLE` command to fill a table of element values for further processing (e.g. ETABLE,modell,svar,1,avg - user-defined label=modell, item=svar, svar number according to the CMM-Usermat output = 1). Detailed informations about the `ETABLE` command you will find [here](https://www.mm.bme.hu/~gyebro/files/ans_help_v182/ans_cmd/Hlp_C_ETABLE.html).
4. To display or to print the element table items use the `PLETAB` and `PRETAB`, respectively (e.g. PLETAB,modell,avg or PRETAB,modell,avg)

> **NOTE**: The ETABLE command stores values (avg, min or max) extract from the nodal. Therefore the representation of discontinuous variables is not suitable. 


## Convergence Difficulties

Unable to converge.  Convergence Failure.  Failure to Converge.  Never nice words to see when you are trying to get your simulation done.  

If you’ve encountered convergence failures while running nonlinear structural analyses in ANSYS Workbench Mechanical, this two part series is for you.  What is a convergence failure?  In a nutshell it means that there is too much imbalance in the system.  The calculated reaction forces do not match the applied loads and even though the program tries hard to make changes to overcome the imbalances, it hasn’t been able to do so and stops.  If we look at the Force residuals under Solution Information, we will see that the solver has been unable to get the force convergence residual, or imbalance force, to drop below the current criterion. The solver is out of options to keep trying, the solution stops and we get an error message.

Now what? Why we have divergence? How can we identify where the problem is? First of all releax... There is a physical or numerical reason for our problem and you will fix it. But do not randomly change settings.

### Locate the convergence difficulties
A general option to pinpoint the location of instability, is to use the nonlinear diagnostic tool in Ansys APDL. More details about its functionality is found in [Ansyshelp webpage](https://ansyshelp.ansys.com/account/secured?returnurl=/Views/Secured/corp/v195/ans_cmd/Hlp_C_NLDIAG.html?q=residuals) or in this nice [presentation](https://de.scribd.com/presentation/381181482/AWS90-Structural-Nonlin-Ch04-Diagnostics) from Amine Bou (although is refered to Ansys workbenach).

In the following it is shown how to plot the Newton-Raphson residuals as contour plots to see where in the model the highest force imbalances are located. Often this is useful information to help us figure out what is going on so we can take corrective action.  First, be aware that we must turn on the Newton-Raphson residual plots prior to solving (use NLDIAG,NRRES,ON in the \solu).  That means you either have to turn them on and re-solve after a convergence failure, knowing that you’ll get the same failure again, or you need to clairvoyantly (or perhaps just prudently) turn on the residuals prior to attempting the initial solve. Why aren’t they on all the time, you ask?  Most likely because they slow things down just a bit and also require a bit more disk space than otherwise, although if the solution runs to completion no Newton-Raphson residual plots are saved. After the solution has stopped, the Newton-Raphson residual plots will be available under the XXX.nrxxx file in the working directory. You can now display the NR Residual Items via General Postproc -> Nonlinear Diagnostics (or use RLNSOL,NRRES,,,,FileID for a quantity plot of the residuals - it's actually the square root of the sum of the squares of the residuals in the global X, Y, and Z directions). So, the plots don’t show us direction information, but they do show where the residuals and hence the force imbalances are the largest.

**HIER BILD RESIDUAL FORCES EINFÜGEN**

### Source of convergence difficulties and how to fix them
The reasion of convergence difficulties can be very complex and hard to identify. You can try first the following things:

* **Descrease or increase the substeps/timesteps**
* **Use deformatoin controll instead of load controll (if it's possible)
* **Increase k_riss sligthly** (k_riss is only used in the CMM-usermat to differ between mechanical models - Therefore we see no problem to set it to 0)
* **switch off the poission reatio** 
* **Change the tolenracne criterions (not really recommended)**. 

But what if this is not helping? In the following are summarize some common cases where a divergence can occur and how you can fix it:

* **DOC Exceeded at 1st subestep:**. This is not really a convergence failure but leads also to numerical instability caused by singular matrix or an unconstrained problem. The following wwarning occurs: **BILD** The model is flawed and you forgot something. Check als BC's, loads, Materials carefully. You can also run the analysis with a simplified model. Use linear elastisch materils to get sure that nothing is wrong in the definition of the entries related to the CMM-usermat. If the linear elastic model don't run, you have most likly forgot to define our constraints. 
* **Compression softening**: It helps to have a look at the principal strains in the grafical output in ANSYS
* **Brittle stress-strain relationship**: Represent a material failure. Try Arc length Method. 
* **Minimum amoutn of reinforcement**: Should work, but the srm is not calcualted in a mechanical right way
* **Plasticity**: If plasticity is present and excessive element distortion occurs, try running the model without plasticity first to determine if the material model is the cause of the problem. If the problem can be isolated to the plasticity material, check the plasticity definition.  Does it become perfectly plastic?  If so, can a plastic hinge (mechanism) form?  Is it possible that elements have such little stiffness that they can distort too much?
* **MPC Elements**: Changed the keyoptions for the MPC elements (or other contact elements). Use keyopt(1) = 0 (rigid link-default) or 1 (rigid beam) and keyopt(2) = 0 (direct elimination method - default) or 1 (lagrange multiplier method). Check out the following [Link](https://www.mm.bme.hu/~gyebro/files/ans_help_v182/ans_elem/Hlp_E_MPC184.htmlgooglgo) for more informations about the MPC element. When it seems from the NR residuals, that the force balance could not be achieved at location where MPC are placed, a refining of the mesh near this region can solve the problem.
* **Element shape distortion:** With high deformation (NLGEOM), node locations are updated with deflections. The element shapes changes accordingly and the new element shape no longer is acceptable. A error message "Error in element formulation" occurs. Samller time steps often fixes this or use other keyoptions for the elements (e.g. mixed U-P formulations). You may need to improve your mesh to obtain elements with better aspect ratios.
* **Contact status:** The contact status changes endlessly (aka "chattering"). That means that the contact elements repetely closed and open in a endelss loop and Internal contact algorithm doesn't recognize the repetition. Ansys can just keep grinding away at it. Decrease contact stiffness could help.
* **Refine your element size:**



