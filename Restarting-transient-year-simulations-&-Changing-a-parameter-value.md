Here we are going to walk through how to restart an ELM run so that you can simulate a new transient period. This is useful for assessing the impact a change to parameter values will have on current (transient) year model output.<br>
Note that this example requires having completed a regular run simulation completed for Kougarok.  Details on how to do run this simulation are available here:[Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT)

# Step 1: Setting up a workspace volume named "elmwork" <br>
* Provided you have completed a regular run for the Kougarok site, you can go ahead and make a workspace volume by running the following code in a terminal window
```
docker volume create elmwork
```

# Step 2: restarting an ELM simulation to produce one year of new transient phase data
* Run the following code in the terminal window
```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1
```
* below this code is broken down by color to tell you what it is doing and some of the settings you can adjust if you want to:<br> 
![trasnient run 1 yr](https://user-images.githubusercontent.com/72757494/195190215-50317698-7dde-4c97-a9dc-a5da1683fb09.png)

# Step 3: Examining new transient year data in Jupyter notebook
