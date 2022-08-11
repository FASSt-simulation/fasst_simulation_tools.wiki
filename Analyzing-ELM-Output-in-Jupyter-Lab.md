!!!! placeholder: TO BE POPULATED WITH INSTRUCTIONS AND EXAMPLES !!!!


**Step 6. Start Jupyter-Lab environment to interact with the simulation outputs. May want to start this in a separate terminal window** <br>
```
docker run -p 8888:8888 -v elmoutput:/home/jovyan/output fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```


<br>

NOTE: You can download the container ahead of time by running:

```
docker pull fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```

<br>

Running this command will start a Jupyter-Lap Docker environment. e.g. 