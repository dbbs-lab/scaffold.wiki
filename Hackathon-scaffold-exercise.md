## Create a - simplified - virtual lesion

We will create a scaffold model of Cerebellum and simulate a lesion removing some cells. 
For simplicity, we will 'cut' a stripe of granule cells from the granular layer 

Create a new directory

    mkdir exercise

Create a new config file

    scaffold make-config my_config.json



In this first part, we just create a 'standard' scaffold

NOTE: if you want to run the code from ipython, in order to see the plots you may need to include the following lines:
```python
import plotly.io as pio
pio.renderers.default = "browser"
```
Now create the following script:

```python
# Importing libraries
from scaffold.scaffold import Scaffold
from scaffold.config import JSONConfig
import scaffold
import numpy as np

# Create a scaffold with x, z size = 150 x 150 micrometers
config = JSONConfig(file='mouse_cerebellum.json')
config.verbosity = 3
config.resize(X=150, Z=150)
scaffold = Scaffold(config)

# Compile the network (i.e., place cells and connect them) and plot it 
scaffold.compile_network(tries=1, output=False)
scaffold.plot_network_cache()
```
Select a cell type and remove a portion of the cells of that type from the scaffold; connection coming from / to those cells must be removed, too. 
We can choose among the following cell types:

 * granule_cell
 * glomerulus 
 * purkinje_cell 
 * golgi_cell
 * stellate_cell
 * basket_cell
 * dcn_cell
 * dcn_interneuron
 * io_cell

```python
# Select a cell type and a spatial area to remove
cellType = 'granule_cell'
eArea = [100,110]
eAxis = 2
cells = scaffold.cells_by_type[cellType]

# Find cells that will be saved from the virtual lesion
boolMask = (cells[:,eAxis].__lt__(eArea[0])) | (cells[:,eAxis].__gt__(eArea[1]))
# Remove damaged cells
scaffold.cells_by_type[cellType] = scaffold.cells_by_type[cellType][boolMask]
# Store their IDs
cellIDs = scaffold.cells_by_type[cellType][:,0]

# Remove all the connection from and to the damaged cells
for set_name, dset in scaffold.cell_connections_by_tag.items():
    pre, post = np.in1d(dset[:,0], cellIDs), np.in1d(dset[:,1], cellIDs)
    pairsToKeep = np.logical_or(pre, post)
    if pairsToKeep.sum() > 0:
        print(set_name)
        scaffold.cell_connections_by_tag[set_name] = dset[pairsToKeep,:]

# Plot the network again (it should be damaged, now)
scaffold.plot_network_cache()
# Save the network in a .hdf5 file
scaffold.compile_output()

```

End!

If you're using an editor (i.e., not directly typing on ipython), run from terminal

    python <script_name.py>


    