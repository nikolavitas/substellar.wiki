Synspec is a numerical code for computing synthetic spectra from a given 1D model atmosphere.

Tlusty and Synspec (Hubeny et al.) are two numerical codes used in astrophysics to compute static 1D model atmospheres (Tlusty) and synthetic spectra from such a model (Synspec). These two tasks are the key issues in the theory of stellar (and substellar and planetary) atmospheres.

There is a few codes in astrophysics that so well documented as Tlusty and Synspec. There are 4 arxiv documents specifying various aspects of the code:

 Paper I: 

 Paper II: 

 Paper III: 

 Paper IV: 

Still, there are many tasks that require only a small portion of the codes, so this extensive documentation may sometimes be a bit confusing. One such task, that I will focus on, is modeling of cool stars in LTE.

Check this file [[file|https://github.com/nikolavitas/idl/blob/trunk/molecular/molecules.pro]]

 

**Q: I want to sythetize LTE spectra of an M dwarf. What is the workflow?**

A: To synthetize the spectra, you first need a model atmosphere. And to compute the model atmosphere, you need an opacity table (because the number of opacity sources in a cool stellar atmosphere is huge due to millions of molecular spectral lines). The steps are: 

1) compute opacity table with Synspec

2) compute model atmosphere with Tlusty using the opacity table

3) compute detail spectra with Synspec. 


**Q: Can I have NLTE transitions in the opacity table?**

No, you cannot. If a transition is NLTE (not LTE) then it is not fully determined by the local temperature and density, and, thus, it cannot be unambiguously computed for a $(T, \rho)$ pair and it cannot be tabulated. However, in Synspec one can exclude certain atomic species and their opacity contribution from the computation of the opacity table. These atomic species may then treated separately in NLTE (hybrid mode). For the moment forget about NLTE and don't ask more questions about it. 

 

**Q: How to compute an opacity table with Synspec? What input information do I have to provide?**

To compute an opacity table one needs to provide the following:

1) Temperature-density grid (i.e. number of points in $T$ and $\rho$ and their spacing)

2) Wavelength grid (i.e. number of points in $\lambda$ and their spacing)

3) Elemental abundances 

4) Detailed list of bound-bound and bound-free transitions, atomic and molecular.

 

**Q: Ok, but how do I set this information to Synspec?**

Synspec and Tlusty work with a system of ASCII files that must be specified in a certain format. The file types are distinguished by there numerical extensions. This system goes back to the early days FORTRAN and it is actually fairly useful, although often a nightmare for a user. As two codes can exchange information (Tlusty provides models for Synspec, Synspec provides opacity tables for Tlusty), same file can be input of one code and output of another. Luckily, the numeration of the files is unique and, at this place, we list all files used by the two codes. 



[[fort.5|File fort.5]] (**standard input file**) <span style="color:red">Here we specify which atomic species contribute to the opacity table and how.</span>