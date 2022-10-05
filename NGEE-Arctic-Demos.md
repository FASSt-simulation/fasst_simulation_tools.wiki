The following resources are the basis for the NGEE Arctic Modex workshop.

## Modex Workshop homework & Slack
[Setting up your Docker Desktop](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Setting-up-your-Docker-desktop) 
is where you where you will find the homework instructions. We request all attendees to complete this homework assignment before the workshop. If you have difficulties, please reach out to the organizers on Slack. <br> 
<br>
[Click here to join NGEE Arctic Modeling Workshop Slack](https://join.slack.com/t/ngeearcticmod-h6x4175/shared_invite/zt-1h48ihv5g-37Bf717HbDtaZ7Ca5PRDOA) (right-click, open in new tab) <br>
<br>

## Basic NGEE-Arctic runs of ELM
This demo illustrates how to execute a single-pixel ELM v2 simulation at each of the four NGEE-Arctic study site (Utqiagvik, Council, Kougarok, Teller). The simulation options include the number of Accelerated Decomposition (AD) spin-up years, standard spin-up years, and finally how many transient years to run each simulation. The default is 200, 600, and 165 years, respectively. The simulations are controlled by [a wrapper script](https://github.com/FASSt-simulation/fasst_simulation_tools/blob/main/elm_scripts/ngeearctic_elm_scripts/olmt_scripts/ngeearctic_site_fullrun_userdata_docker.sh) that utilizes the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT), developed and maintained by Dan Ricciuto ([ricciutodm@ornl.gov](mailto:ricciutodm@ornl.gov)). OLMT controls the creation, configuration, and execution each simulation, and at the completion of each simulation the wrapper calls the "nrcat" in the [NCO](https://nco.sourceforge.net/) library to concatenate all transient simulation years and model variables into a new output file called "ELM_output.nc".  For each simulation set, we will use the "ELM_output.nc" file to analyze the model output in [Jupyter-Lab](https://jupyter.org/) notebooks.

<br>

### How to get started with basic ELM simulations:
Instructions for running basic ELM simulations are located in <a href="https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT">Running ELM for NGEE Arctic Field Sites using OLMT</a>

<br>

## How to look at model output in Jupyter notebook <br>

_Verity is working on this next_
[Analyzing Output in Jupyter-Lab](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab) Instructions for using the NGEE-Arctic [jupyter-lab](https://jupyter.org/) container to view and analyze model output

<br>
<br>

### Advanced Demos
[AK-K64 NGEE-site Quick Start Guide 2: Conducting a single-year transient simulation](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run) Run a 1-year transient simulation to use with additional advanced demos

[AK-K64 NGEE-site: Modifying a vegetation parameter - Specific Leaf Area](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2a:-Modifying-the-vegetation-parameter-Specific-Leaf-Area) This example 2B runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-modified plant physiological parameter, slatop, Specific Leaf Area (SLA) at top canopy (unit: m2/gC).


[AK-K64 NGEE-site Custom Run - example 1](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64-NGEE-site-Customized-Run)
A custom single-pixel ELM simulation example for the Kougarok Mile 64 study site, using data partially from intensive studies and GSWP3/Daymet4 meteorological data. This example shows how to run OLMT directly to setup a custom K64 run with a user-selected number of spinup years

[AK-K64G OLMT Ensemble - example 1](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-OLMT-Ensemble-Demo)
A single-pixel ensemble ELM simulation example for the Kougarok Mile 64 study site. This example shows how to run OLMT to setup a custom ensemble AK-KG64 run with a user-selected number of spinup years and the provided OLMT example parameter option file

[AK-K64G OLMT Scaling - example 1](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-OLMT-Scaling-Demo)
A single-pixel ensemble ELM simulation example for the Kougarok Mile 64 study site. This example shows how to run OLMT to scale temperature and precipitation (rain/snow) separately and jointly. We analyze output against a base case to look at how these changes in scaling meteorological data will change different model outputs.

<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)