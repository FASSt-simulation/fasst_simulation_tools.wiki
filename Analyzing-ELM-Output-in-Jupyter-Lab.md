## Running Jupyter-Lab and Analyzing ELM Output

### Step 1. Start communication with Jupyter-Lab environment
*   In a terminal window run the following code:

```
docker run -p 8888:8888 -v elmdata:/home/jovyan/inputdata -v elmoutput:/home/jovyan/output fasstsimulation/fasst_simulation_tools:elmlab_3.3.2
```
The different parts of this code are broken down by color below <br>
![Jupyter comms code breakdown](https://user-images.githubusercontent.com/72757494/194899446-8aa66ae6-ecd3-4a99-b629-bd9525395010.png)


*   Running this command will start a JupyterLab Docker environment and the terminal window will look like this:<br>
![Screen Shot 2022-09-22 at 4 33 52 PM](https://user-images.githubusercontent.com/3067369/191845739-d801c3e7-d7f0-4d06-b387-4002f41d111d.png)<br>


*   To access the JupyterLab environment just copy and paste the URL that starts with "http:// 127.0.0.1:8888/lab? token=..." from the terminal window into your browser and hit enter. Note that each time you start a JupyterLab  environment, a unique URL will be generated. <br>
![Screen Shot 2022-09-22 at 4 34 53 PM](https://user-images.githubusercontent.com/3067369/191845919-49cb7b40-cd6b-4ba3-9eca-f56d366d7f05.png)<br>

*   You should then see a Jupyter-Lab environment in your browser:<br>
![Screen Shot 2022-09-22 at 4 37 44 PM](https://user-images.githubusercontent.com/3067369/191846327-3a7fe224-0bb5-4444-b2d5-033159b78460.png)


### Step 2. Run Jupyter notebook scripts to look at ELM output <br>
*   After your notebook environment starts in your browser, you can open and run different notebook scripts.  You can find example scripts on the "scripts" folder on the left of the screen, e.g. br>
![Screen Shot 2022-09-22 at 4 39 40 PM](https://user-images.githubusercontent.com/3067369/191846664-9b5993e5-9cd0-4ae9-ac4e-7f355e9151df.png)

*   In the script folder, find the built-in notebook "plot_ELM_radiation.ipynb". You may need to expand the sidebar menu using your cursor so that you can read the full names of the notebooks listed. You can double click on the notebook script to open it in the viewer on the right. You will see a document open in the workspace that says "Tutorial: _Exploring radiation components of ELM Simulations at NGEE Sites_"
 <br>
*   At this screen there are a few details worth pointing out in 
<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)