### Wrapper scripts by Amos Gedalyahu, Lior Golgher and Hagai Hargil
### Main analysis method by EP's CNMF algorithm

## Dependencies
The main dependency is [CVX](http://cvxr.com/cvx/download/). Other dependencies are listed in the main page of [`ca_source_extraction`](https://github.com/epnev/ca_source_extraction#dependencies).

## Operation
### Inputs
The algorithm expects one or more `.tif` files as inputs. The first step of the algorithm is to separate the Calcium data channel from the rest of the imaging channels. The algorithm currently assumes that this data channel is the first channel (green in PBLab's 2P microscope). There's a parameter called `numOfChannels` in the main script that controls the number of channels that were recorded on the `.tif` file, make sure to update it.

The input `.tif` files can be located in different folders, but each time one runs the algorithm all of the `.tif`s should be of the same field of view. Otherwise EP's algorithm won't be able to analyze them correctly.

The analog file containing the data from the speedometer and puff stimulations should be located in the same folder of the `.tif` stack.

#### Assumptions regarding the input:
* `.tif` file.
* Same FOV for all files (EP's assumption).
* Can be loaded into memory (less than ~200 GB currently).
* First data channel contains the actual Calcium data.
* Analog files in the same folder as `.tif` file, containing `analog` in their filename and structured as a [X by 2] vector.

---

### Running the script
The main script is called `main_RunCalciumPipeline.m`, and is located in `/data/MatlabCode/PBLabToolkit/CalciumDataAnalysis`. When running the script, the first GUI that opens asks the user to define the main folder that contains all the data, i.e. the parent folder that contains all `.tif` files that will be analyzed in the current session. The results of the algorithm will be saved in this folder, in a newly-generated `/results/` folder.

After choosing the folder, a second GUI will open, asking the user to choose the specific `.tif`s to analyze. One can also choose a full folder to analyze.

From this point on the algorithm will run for at least several minutes, first separating the channels in the `.tif` and then finding the actual active components in the data. Then, a third GUI (made by EP) will open, asking the user to better define the actual cells to be analyzed. After changing the parameters close the GUI to make the algorithm move onward with the analysis. This is the last needed intervention from the user.

---

### Output
The final output of the algorithm is a structured array, `EP_FILES_COMPILED`, containing the data after basic analysis and segmentation. It will be saved in the `/results/` folder under the main folder.

---

### Editorial note - parameters changed in EP's algorithm:
1. Change the max component size in the GUI:
`utilities/gui_components.m`, line 40
2. Adding prints before and after start of GUI:
`run_pipeline.m`, lines 132 & 136.
3. Remove the `clear`, `files`, `FOV` and `numFiles` and folder selection GUI at the start of `run_pipeline.m`.
4. Allow the code to work with data that was already loaded into the workspace:
`run_pipeline.m`, `for` loop starting at around line 15 - 
`fullname = files(i).filename`
`normcorre_batch(files(i).name, options_...)` (at two locations).
5. Comment out unnecessary `fprintf`s - lines 107 and 119 in `run_CNMF_patches.m`.
6. Increase maximal size of cells - line 233 in `deconvolution/MCMC/cont_ca_sampler.m`, and line 40 in `utilities/gui_components.m`.
7. Delete the `jsf` variable from `plot_contours.m` and remove its calculation from the end of that file.
8. Line 44 of `run_pipeline.m`, change the fr variable to be `floor(header.fps);`