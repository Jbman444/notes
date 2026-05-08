MT3D
========================

# how should now what every line does and how

Example Review

/home/jorge/github/flopy_documents/working/Flopy_exercise.ipynb

Lx = 310
Ly = 310


nrow = 31
ncol = 31

nlay = 1  # only one layer

delr
delc = Ly / nrow  # size of each block  length of domain divided by number of voxels



top = np.ones((nrow, ncol) # 2D matrix representing top of the domain

botm = np.zeros((nrow, nocol)) # 2D matrix representing the bottom of the domain

perlen = 27 ??????


Dis package

dis = mf.ModflowDis(mf_model, nlay, nrow, ncol, delr = delr, delc = delc, 
                    top = top, botm = botm, laycbd = 0, itmuni=4, perlen = perlen, 
                    nstp = 1)

stress periods = nper
 perlen  = array of stress period lengths
 
 
nstp = # of time steps in each stress period
laycbd = int or array indicating layer of quasi 3d confining bed 
                    
                    
 modflow model 