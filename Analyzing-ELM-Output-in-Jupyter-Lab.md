## Running Jupyter-Lab and Analyzing ELM Output

### Step 1. Start Jupyter-Lab environment to interact with the simulation outputs. 
* You may want to start this in a separate terminal window from your ELM simulation window

You can use the base jupyter-lab container for analyzing ELM output
```
docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output \
fasstsimulation/fasst_simulation_tools:elmlab_3.3.2
```

<br>
If you have a Google Earth Engine (GEE) account you can also use our jupyter-lab that contains the GEE libraries and provides examples comparing ELM output with different remote sensing data

```
docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output \
fasstsimulation/fasst_simulation_tools:elmlab_gee_3.3.2
```

<br>

Running this command will start a Jupyter-Lap Docker environment. e.g. 

![Screen Shot 2022-09-22 at 4 33 52 PM](https://user-images.githubusercontent.com/3067369/191845739-d801c3e7-d7f0-4d06-b387-4002f41d111d.png)


To access this environment just copy and paste the "http://127.0.0.1:8888/lab?token=..." URL into your browser.  For example in this case,
```
http://127.0.0.1:8888/lab?token=8540b11a932d24109971d8b24adc28e7cf7d1320a522eb43
```

![Screen Shot 2022-09-22 at 4 34 53 PM](https://user-images.githubusercontent.com/3067369/191845919-49cb7b40-cd6b-4ba3-9eca-f56d366d7f05.png)


Copy this URL and API key into your local web browser then hit "enter" to run the Jupyter-Lab environment. 

![Screen Shot 2022-09-22 at 4 36 17 PM](https://user-images.githubusercontent.com/3067369/191846124-4a613b89-70ec-408e-8e84-6740c73d7b65.png)

You should then see a Jupyter-Lab environment, e.g. 

![Screen Shot 2022-09-22 at 4 37 44 PM](https://user-images.githubusercontent.com/3067369/191846327-3a7fe224-0bb5-4444-b2d5-033159b78460.png)


After your notebook environment starts, you can then open and run different notebook scripts.  You can find example scripts on the "scripts" folder on the left of the screen, e.g. 

![Screen Shot 2022-09-22 at 4 39 40 PM](https://user-images.githubusercontent.com/3067369/191846664-9b5993e5-9cd0-4ae9-ac4e-7f355e9151df.png)

If you open this script folder, you will find a set of different built-in notebooks you can run, e.g. "plot_ELM_radiation.ipynb". You can double click on the notebook script to open it in the viewer on the right, e.g. 

![Screen Shot 2022-09-22 at 4 41 20 PM](https://user-images.githubusercontent.com/3067369/191846941-9b7ec671-aa4e-46c1-8147-d311d82bd952.png)

<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)