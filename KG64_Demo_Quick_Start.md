## NGEE-Arctic: KG64 simulation example
This example runs a single-pixel ELM v2 simulation at the Kougarok Mile 64 study site. The simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

### Quick Start Example

**Step 1. Download or update your local copy of the ELM Docker container** <br>

```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee
```

**Step 2. Create docker volume named "elmdata"** <br>

```
docker volume create elmdata
```

**Step 3. Create docker volume named "elmoutput"** <br>

```
docker volume create elmoutput
```

**Step 4. Download the met forcing datasets. This only needs to be done once and can be reused for subsequent ELM simulations as long as you maintain the elmdata volume** <br>

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```

**Step 5. Run the model using OLMT. This example using the built-in script OLMT_docker_example.sh** <br>
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/OLMT_docker_example.sh
```

**Step 6. Start Jupyter-Lab environment to interact with the simulation outputs. May want to start this in a separate terminal window** <br>
```
docker run -p 8888:8888 -v elmoutput:/home/jovyan/output fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```