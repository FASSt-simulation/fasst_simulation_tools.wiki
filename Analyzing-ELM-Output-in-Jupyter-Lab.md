!!!! placeholder: TO BE POPULATED WITH INSTRUCTIONS AND EXAMPLES !!!!

## Running Jupyter-Lab and Analyzing ELM Output

### Step 1. Start Jupyter-Lab environment to interact with the simulation outputs. 
* May want to start this in a separate terminal window
```
docker run -p 8888:8888 -v elmoutput:/home/jovyan/output \
fasstsimulation/fasst_simulation_tools:fasst_jupyterlab_3.3.2
```

<br>

NOTE: You can download the container ahead of time by running:

```
docker pull fasstsimulation/fasst_simulation_tools:fasst_jupyterlab_3.3.2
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

To generate a static diagnostic figure of ELM output at the AK-K64G (Kougarok hillslope) site, you can run the provided python script: "XXXXX". The easiest way to do this is to start the Jupyter-Notebook container, then in the Launcher click "Terminal" under "Other"

![Screen Shot 2022-08-11 at 1 36 03 PM](https://user-images.githubusercontent.com/3067369/184197501-a6275f07-f68a-484e-9e80-b26eece14ab3.png)

That will bring up the Terminal window
![Screen Shot 2022-08-11 at 1 36 54 PM](https://user-images.githubusercontent.com/3067369/184197628-d7b989b9-7390-4b7e-88c6-ee74cc1c73cb.png)

Then type change into the "work" directory by typing ```cd work``` in the terminal and hit "enter". You will then be in the work folder, which is a location that you can save plot output or custom scripts

![Screen Shot 2022-08-11 at 1 38 25 PM](https://user-images.githubusercontent.com/3067369/184197944-e1e5ed29-29a5-4991-b2b0-a13185425578.png)

Once in the "work" directory, you can then run the python script, e.g. 

```python3 ../scripts/plot_KG64_ELM_output.py```

![Screen Shot 2022-08-11 at 1 39 37 PM](https://user-images.githubusercontent.com/3067369/184198171-83bd2645-942a-46b2-8136-a4d4d8da18bc.png)

Once that finishes executing, you should see two new files in the "work" directory:
![Screen Shot 2022-08-11 at 1 40 39 PM](https://user-images.githubusercontent.com/3067369/184198406-cb43a9fd-753e-4a37-96f9-0c62c520d07e.png)

You can double-click both to open these in the Jupyter environment or you can right click and download to your host computer, e.g. 

![Screen Shot 2022-08-11 at 1 42 08 PM](https://user-images.githubusercontent.com/3067369/184198659-a76ed23a-2ac4-4505-8fe4-1010f612ac1d.png)

Show example figures here!!! Use versions based on proper spinup length



### Step 3. Analyzing output in a step-by-step Notebook environment

!!! ADD LINKS TO NOTEBOOK EXAMPLES HERE !!!

[Jupyter Notebook Example: AK K64G](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Jupyter-Notebook-Example--AK-K64G---visualizing-ELM-output#how-to-run-dockercontainer-of-jupyter-notebook-for-visualizing-elm-output)
Step-by-step Jupyter Notebook example for analyzing ELM output at the AK-K64G site

!!!  MORE HERE !!!