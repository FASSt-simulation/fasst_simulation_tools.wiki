This example runs a single-pixel ELM v2 simulation at the Utqiagvik BEO study site. The simulation is created, configured, and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto ([ricciutodm@ornl.gov](mailto:ricciutodm@ornl.gov)).

## Quick Start Example

### Step 1. Download or update your local copy of the ELM Docker container

```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee
```

### Step 2. Create docker volume named "elmdata". 
* This only needs to be done once and can be reused for additional ELM simulation experiments

```
docker volume create elmdata
```

### Step 3. Create docker volume named "elmoutput". 
* This only needs to be done once and can be reused for additional ELM simulation experiments

```
docker volume create elmoutput
```

### Step 4. Download the met forcing datasets. 
* This only needs to be done once and can be reused for subsequent ELM simulations as long as you maintain the elmdata volume

```
docker run -t -i --hostname=docker --user modeluser -v \
elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee \
/scripts/download_elm_singlesite_forcing_data.sh
```

### Step 5. Run the model using OLMT.
* This example uses the built-in script OLMT_docker_example.sh to setup the simulation for the AK-BEOG (Utqiagvik BEO site) and set the options, including the number of AD and final spinup simulation years before running the transient simulation

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
-v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee \
/scripts/OLMT_docker_example.sh --site_name=beo --ad_spinup_years=200 --final_spinup_years=600
```

**Note:** The simulation above will take 2+ hours to complete. To run a shorter simulation you can modify the spinup duration by changing the "--ad_spinup_years=200" and "--final_spinup_years" options.  For example:

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
-v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee \
/scripts/OLMT_docker_example.sh --site_name=beo --ad_spinup_years=20 --final_spinup_years=30 \
--transient_years=5
```

You can also define the run options outside of the full run command:

```
site=beo
adspinup=20
finspinup=30

docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
-v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee \
/scripts/OLMT_docker_example.sh --site_name=${site} --ad_spinup_years=${adspinup} \
--final_spinup_years=${finspinup}
```
Which may be useful for setting up custom ELM run scripts or automating different simulations

After you submit this command, you should see a summary of the run options provided. This should include the site and spinup options you selected.

![Screen Shot 2022-08-11 at 9 13 36 AM](https://user-images.githubusercontent.com/3067369/184141689-743a2a00-fe64-4ac2-8b8e-c5dc138905c6.png)




TODO:
!!! NEED NOTES HERE ON WHAT THE SITE NAME AND RUN OPTIONS ARE AND WHY !!!

<br>

Once running, you should see output similar to below once the ELM simulations start

![Screen Shot 2022-08-11 at 9 18 54 AM](https://user-images.githubusercontent.com/3067369/184142515-9248ad13-4e34-4912-8835-372fe873ce2b.png)


<br>

### Step 6. Analyze the ELM output using the provided jupyter-lab notebook

Follow these instructions for analyzing ELM output: [URL HERE!!!]


<br>
<br>

### [Return to NGEE-Arctic Demos](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/NGEE-Arctic-Demos)