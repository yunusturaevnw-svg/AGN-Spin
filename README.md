# AGN-Spin

Code, data and results for: Turaev, Ahmedov, Yuan, Rayimbaev, "Which Black Hole Spin Bounds Survive a Free Inner Disk Radius?" (ApJ Letters, submitted).

Contents (after extraction of the archives):
- code/ : Python codes (Kerr ray tracing, Fisher and profile-likelihood analysis, emulator, reflection benchmark, Monte Carlo, figure and table scripts)
- code/results/ : machine-readable results (JSON)
- code/obs/ : analysis of the Fermi 4LAC catalogs
- code/relxill_ref/ : official relline/relxill/xillver reference spectra (LGPL v3)
- code/xspec_template/ : PyXspec templates for a real-data Model A/B test
- code/data/ : ray-traced grids (grid3, grid4)

Requirements: Python 3.10+, numpy, scipy, numba, matplotlib, emcee, astropy. Run scripts from code/.
