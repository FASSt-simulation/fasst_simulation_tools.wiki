## NGEE-Arctic: AK-K64G simulation example
This example runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located. The simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

### Quick Start Example
_Note that it's assumed that you did the NGEE Arctic Modex workshop homework ([Setting up Docker & downloading met data](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Setting-up-your-Docker-desktop))_


#### Step 1. Run the model using OLMT. <br>

* This example uses the built-in script OLMT_docker_example.sh to setup the simulation for the AK-K64G (Seward Peninsular Kougarok mileage 64 site ) and set the options, including the number of AD and final spinup simulation years before running the transient simulation

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/OLMT_docker_example.sh --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600

```

**Note:** The simulation above will take 2+ hours to complete. 



<br>

#### NEXT, visualizing ELM outputs using jupyter notebook. 

See (Visualizing AK-K64G simulation results)[https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Jupyter:-Analyzing-ELM-Output-in-Jupyter-Lab-(AK-K64G-Example)#how-to-run-dockercontainer-of-jupyter-notebook-for-visualizing-elm-output---ak-k64g-example]
