
***
# Breaking up a data cube into bitesized chunks
***

The basic premise for the fitting procedure is to break a data cube into manageable bitesized pieces that can be distributed throughout the team for fitting the spectral averaging areas (stage 2; as if you are fitting a smaller data cube). The results of this procedure will be combined back into a single file that will be passed to `ScousePy` for the automated decomposition (s3). The following describes the process that breaks the cube up. For the pilot study **you need not do anything** (instead, simply run from stage 2 onwards). However, this will be important to document in order to distribute the workload for the ACES data. 

## Data prep

To prepare the data for analysis I used the following codes and followed the below procedure:

1. `noise_map.py` : Using the [PHANGS](https://github.com/akleroy/phangs_imaging_scripts) recipe for noise estimation throughout the cube. This generates an output file with equivalent dimensions to the input cube which describes the local noise (see [Leroy et al. 2021](https://ui.adsabs.harvard.edu/abs/2021ApJS..255...19L/abstract)). 
2. `mask_map.py` : the data cube plus mask were then passed to the PHANGS recipe for masking. I used the strict mask functionality, with an additional intensity threshold set using [spectral-cube](https://spectral-cube.readthedocs.io/en/latest/) of 0.1 (map units). The aim here was to get rid of the noisy regions around the edges of the map, that would otherwise be included in our decomposition. Note that the `strict_mask` routine of PHANGS produces a 3D mask by default (ideal for e.g. masked moment analysis; again see [Leroy et al. 2021](https://ui.adsabs.harvard.edu/abs/2021ApJS..255...19L/abstract)). However, we do not want this for `ScousePy` since the noise channels are used for noise computation. So I collapse the 3D mask into 2D, including all pixels that have at least 1 non-masked voxel in 3D. The result is a 2D mask called `HC3N_TP_7m_12m_feather.mask2d.fits`, which we will pass to `ScousePy` for the creation of the chunks. 

## Creating the chunks

To create the chunks I ran `create_chunks.py`. But before running stage 1, I first created the configuration files as well as the output directory structure using:

> datadir='./' <br>
outputdir='./' <br>
filename='HC3N_TP_7m_12m_feather' <br>
config_file=scouse.run_setup(filename, datadir, outputdir=outputdir)

This creates the directory structure under `HC3N_TP_7m_12m_feather`:

> HC3N_TP_7m_12m_feather/ <br>
---config_files/ <br>
------coverage.config <br>
------scousepy.config <br>
---stage_1/ <br>
---stage_2/ <br>
---stage_3/ <br>
---stage_4/ <br>

I then manually edited the following keywords in the `coverage.config` file:

* `mask_coverage = 'HC3N_TP_7m_12m_feather.mask2d.fits'`
* `vel_range = [-50, 200.0]`
* `wsaa = [20]`

Next I re-ran the script, this time in full i.e.

> datadir='./' <br>
outputdir='./' <br>
filename='HC3N_TP_7m_12m_feather' <br>
config_file=scouse.run_setup(filename, datadir, outputdir=outputdir) <br>
s = scouse.stage_1(config=config_file, interactive=False, nchunks=30 )

This script runs the coverage non-interactively (`interactive=False`) using our modified values in the configuration file (`coverage.config`) and breaks up the list of spectral averaging areas into 30 individual chunks (`nchunks=30`). The outcome is that the directory `HC3N_TP_7m_12m_feather/stage_1/` is then populated with a series of files each containing ~150 spectra with the following naming convention: `s1.[chunkID].scousepy`. These will be individually loaded by `ScousePy` during the next phase of the process which is the distributed fitting of the spectral averaging areas.

![chunks](https://user-images.githubusercontent.com/11787340/178719497-332bc9bb-5d53-46b7-a9a3-2788c21f55c9.png)

