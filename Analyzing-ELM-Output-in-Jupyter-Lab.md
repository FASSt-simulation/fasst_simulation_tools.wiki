!!!! placeholder: TO BE POPULATED WITH INSTRUCTIONS AND EXAMPLES !!!!

## Running Jupyter-Lab and Analyzing ELM Output

### Step 1. Start Jupyter-Lab environment to interact with the simulation outputs. 
* May want to start this in a separate terminal window
```
docker run -p 8888:8888 -v elmoutput:/home/jovyan/output \
fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```

<br>

NOTE: You can download the container ahead of time by running:

```
docker pull fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```

<br>

Running this command will start a Jupyter-Lap Docker environment. e.g. 

screenshot here


To access this environment just copy and paste the "http://127.0.0.1:8888/lab?token=..." URL into your browser.  For example in this case,
```
http://127.0.0.1:8888/lab?token=26875ccc8cf654290e7da5c189ce257ef2f4291b2e847d92
```

screenshot here

Then hit "enter" to run the Jupyter-Lab environment. You should see a Jupyter-Lab environment, e.g. 


screenshot here


### Step 2. Run the example diagnostic plotting script in Jupyter-Lab

Screenshots here!!

Show example figures here!


### Step 3. Analyzing output in a step-by-step Notebook environment

!!! ADD LINKS TO NOTEBOOK EXAMPLES HERE !!!

[Notebook Example: AK K64G](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Notebook-Example---AK-K64G)
Step-by-step Jupyter Notebook example for analyzing ELM output at the AK-K64G site

!!!  MORE HERE !!!