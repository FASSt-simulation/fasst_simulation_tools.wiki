
# 1. Download the Docker Desktop Application 
*    This download will likely take 2-3 minutes and can be accessed at: https://docs.docker.com/get-docker/ <br>
*    What is Docker Desktop?  Docker Desktop "enables developers to locally build, share, and run containerized applications and microservices. Docker Desktop includes Docker Engine, Docker CLI client, Docker Build/BuildKit, Docker Compose, Docker Content Trust, Kubernetes, Docker Scan, and Credential Helper. Docker Desktop is for Mac and Windows and includes the Docker Dashboard for working with local and remote container images, Dev Environments and more new features are being delivered every month such as Volume Management." <br>
*    You can learn more about containers here: https://www.docker.com/resources/what-container/ 

***

# 2. Install Docker Desktop on Your Computer 
*    Open the Docker Desktop Installer that you downloaded. Note that this will require having administrative privileges on your computer.
<br>_**Windows users:**_ When prompted, uncheck the box "Use WSL 2 instead of hyper-V (recommended)"
*    There will be a lot of code whizzing by as files are unpacked and the like
* Close the installation box when it is done
   
***

# 3. Open Docker Desktop and Modify Settings 
*  Open Docker Desktop <br>
_**Windows users:**_ you will need to do this by right-clicking on the app and selecting "Run as administrator" <br>
* Skip the Docker tutorial. <br>
* Go to Settings by opening the gear symbol in the upper right hand corner of the Docker app <br>
*    Select the "Resources" tab on the left-hand menu <br>
*    Select "Filesharing" tab on the left-hand menu under "Advanced" <br>
*    Select the "+" symbol and add your computer's main drive here so Docker can access and write to your computer. <br>
_**Windows users:**_ this will probably look like "C:\Users\username"<br>
_**Mac users:**_ this will probably look like "/Users/username" <br>
If you don't want to share your whole drive, you can also add only specific folders, e.g. "/Users/username/scratch"<br>

* When you are done the Resources file sharing table should look something like the images below <br>
_**Windows users:**_ (your username & address should show up instead of vsi!) <br>
![Capture](https://user-images.githubusercontent.com/72757494/188006845-9ad8396c-8fb5-4570-9942-151a4e49d024.PNG) <br>

_**Mac or Linux users:**_ (your username & address should show up instead of sserbin!)<br>
![Screen Shot 2022-09-30 at 8 51 18 AM](https://user-images.githubusercontent.com/3067369/193273559-53e09685-a858-43f0-9a34-90be464cc557.png)


* Hit the "X" on the top bar across from Settings to go back to the main Docker screen <br>
![Screen Shot 2022-09-30 at 8 49 42 AM](https://user-images.githubusercontent.com/3067369/193273334-3a04be9c-b01d-4cc4-9bf2-35d81ede93d5.png)


_**Troubleshooting notes:**_ If Docker Desktop fails to start, you may need to uninstall and reinstall the program. A very common mistake for Windows users to is to forget to run with administrative privileges! This is an easy one to forget and even doing it once will muck things up for future runs. If this happens to you, the easiest thing to do is uninstall and reinstall Docker Desktop.

***

# 4. Defining Docker Volumes (2 options)
   Option 1: Graphically
   * In the Docker desktop app, select the "Volumes" tab on the left-hand menu
   * Click the "Create (+)" button the upper right-hand corner
   * In the popup window, name your volume elmdata and hit "Create"
   * Make another volume called elmoutput

   Option 2: Command Line
   * Open a terminal window on your computer <br>
 _**Windows users:**_, do this by going to the search bar on your bottom taskbar and search/select "Windows PowerShell"<br>
 _**Mac users:**_, click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "Terminal", then open the Terminal program.
   * In the terminal window type or just copy and paste `docker volume create elmdata` into your terminal and hit enter
   * In the terminal window type or just copy and paste `docker volume create elmoutput` into your terminal and hit enter
   * You can check that this was successful by opening the docker app and navigating to the "Volumes" tab on the left hand menu. There should be 2 new volumes visible in the table that are called elmdata and elmoutput.

Regardless of whether you followed option 1 or 2, your Docker desktop volumes should now look like this: 
![image](https://user-images.githubusercontent.com/72757494/183954471-658aa0f7-95aa-42f7-9db1-0cba9c39f727.png)

***

# 5. Download ELM Docker Container<br>
Note: you need to know what type of processor you are running because we have slightly different ELM containers setup for computers with standard AMD64 processors (most users) and versus ARM64 processors (in newer Mac computers running Apple Silicon chips).

* Open a terminal window on your computer. <br>
 _**Windows users:**_ do this by going to the search bar on your bottom taskbar and search/select "Windows PowerShell" <br>
 _**Mac users:**_ click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "Terminal", then open the Terminal program <br>

* The names of the ELM Docker containers are "elm_v2-for-ngee" for AMD64 processors (likely most users) and "elm_v2-for-ngee_arm64" for ARM64 processors (e.g. Apple Silicon chips). You need to choose the appropriate commands to download the appropriate container based on your processor type <br>
_**Most users:**_ In the terminal window type or copy and paste `docker pull fasstsimulation/elm-builds:elm_v2-for-ngee` into your terminal and hit enter <br>
_**ARM64 users:**_ In the terminal window type or copy and paste `docker pull fasstsimulation/elm-builds:elm_v2-for-ngee_arm64` into your terminal and hit enter <br>

* The download can take around 10 minutes or more to complete. If it is going well, your terminal window will show progress with a series of arrows that grow from left to right during each file's download.

![image](https://user-images.githubusercontent.com/72757494/183970263-87cd2459-da07-420e-8496-7b952b710965.png)

* When this download is done, you can check that the container made it into your docker app. Select the "Images" tab in the left-hand menu in Docker. There should be an item that has an name "fasstsimulation/elm-builds" (NAME column) and "elm_v2-for-ngee" (TAG column).

![image](https://user-images.githubusercontent.com/72757494/193109488-37e4f880-2a3a-4a8f-aeb2-9fefaf4a4f47.png)
 
***
# 6. Download meteorological data (2 options)
For both options, note that there are slightly different commands based on what type of processor your computer uses.

Option 1: Basic functionality<br>
* Open a terminal window on your computer the same way you did for previous steps (using the same one again is fine too if it is still open!)
* Type or just copy and paste the following command into your terminal and hit enter <br>
_**Most users:**_
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```
   _**ARM64 users:**_
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee_arm64 /scripts/download_elm_singlesite_forcing_data.sh
```

* If the meteorological data download is working, you should see the download progressing with an arrow bouncing left to right like this
![image](https://user-images.githubusercontent.com/72757494/193110661-1146896c-bfe3-4217-b8a6-b3eb50358bdf.png)

* When the download is done, you can look in the volumes on your Docker app and see that the elm data folder is now at ~1.2GB

Option 2: Advanced, download a copy of the meteorological data to your computer
* Create a local directory on the host computer to contain the met forcing data by running this code in your terminal
`mkdir -p ~/elmdata`
Note that the terminal window will spit back an address for this new folder that looks like this

![image](https://user-images.githubusercontent.com/72757494/193111152-8d6d0463-6772-4897-9ceb-a11e2c7d63cf.png)

* Download the data to this location by typing the following code BUT you will need to modify the folder location to match the address on you computer where the folder elmdata lives that showed up when you ran the above command (Ie, remove and replace C:/Users/vsi/scratch/) <br>
_**Most users:**_
```
docker run -t -i --hostname=docker --user modeluser -v C:/Users/vsi/scratch/elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
``` 
_**ARM64 users:**_
```
docker run -t -i --hostname=docker --user modeluser -v /Users/username/scratch/elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee_arm64 /scripts/download_elm_singlesite_forcing_data.sh
``` 

* If this is working you will see lot of lines of code ending in .nc flash by <br>
* The download will pause at one point and ask if you want to replace or a file. Hit y and enter <br>
* When you are done, the last line on the terminal will read *** DONE*** <br>
* Navigate to the elmdata folder on your computer and check that it is full of data (should be ~1.2GB in size)

***
# 7. Download JupyterLab Docker container for analyzing ELM output (2 Options)
We are going to be using JupyterLab for exploring output from the ELM model runs. JupyterLab is a environment that allows python code, notebooks, and data to be bundled together. We have setup a specific container on Docker for a JupyterLab that includes code for graphing and analyzing ELM output so that will give folks a few basic tools for data exploration without having to learn python from scratch. 
You can learn more about JupyterLab here: https://jupyterlab.readthedocs.io/en/stable/getting_started/overview.html 

Option 1: Basic Functionality
* Open a terminal window on your computer (or use existing terminal window). 
_**In Windows**_, do this by going to the search bar on your bottom taskbar and search/select "**Windows PowerShell**." _**On a Mac**_, click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "**Terminal**", then open the Terminal program <br>

Option 2: Advanced, allows for interface with Google Earth Engine (GEE)
* The names of the JupyterLab containers are "**elmlab_3.3.2**" for the basic environment (most users) and "**elmlab_gee_3.3.2**" for an environment containing the Google Earth Engine (GEE) and geemap libraries, allowing for comparison of ELM with GEE layers. Using "elmlab_gee_3.3.2" requires that you have a [GEE account](https://earthengine.google.com/faq/) <br>

After you get the
* To get the jupyter-lab image, in the terminal window type or just copy and paste `docker pull fasstsimulation/fasst_simulation_tools:elmlab_3.3.2` for the base jupyter-lab environment or for GEE `docker pull fasstsimulation/fasst_simulation_tools:elmlab_gee_3.3.2` into your terminal and hit enter <br>

***
After all of these steps, you should have the two primary Docker images on your computer. You can check this in your open terminal by running, `docker image ls`
![Screen Shot 2022-09-30 at 9 58 58 AM](https://user-images.githubusercontent.com/3067369/193286379-eed5d977-fd42-49ab-8fb6-b085eb481574.png)


***
# CONGRATULATIONS 
_**You are ready for the NGEE Arctic Modex workshop!**_

![image](https://user-images.githubusercontent.com/72757494/188019766-64b69c9f-de6d-4b82-acb4-a41919946fa1.png)

<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)
