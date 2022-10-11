Here we are going to walk through how to restart an ELM run so that you can simulate a new transient period. This is useful for assessing the impact a change to parameter values will have on current (transient) year model output.<br>
Note that this example requires having completed a regular run simulation completed for Kougarok.  Details on how to do run this simulation are available here:[Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT)

# Step 1: Setting up a workspace volume named "elmwork" <br>
* Provided you have completed a regular run for the Kougarok site, you can go ahead and make a workspace volume by running the following code in a terminal window
```
docker volume create elmwork
```

# Step 2: restarting an ELM simulation to produce new transient phase data

# Step 3: Examining new transient year data in Jupyter notebook
