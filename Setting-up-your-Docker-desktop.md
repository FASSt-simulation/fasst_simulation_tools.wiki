
# 1. Download the docker desktop app 
*    This can be found at: https://docs.docker.com/get-docker/ 
*    Note that this download will likely take 2-3 minutes

***

# 2. Install Docker desktop on your computer 
*    Note that this will require having administrative privileges on your computer
*    Open the Docker Desktop Installer that you downloaded
*    When/if prompted, UNCHECK the box "Use WSL 2 instead of hyper-V (recommended)"
   
***

# 3. Open Docker Desktop app and modify the "resources" options 
*    Go to Setting by opening the gear symbol in the upper right hand corner of the Docker app
*    Select the "Resources" tab on the left-hand menu
*    On the main screen modify: CPUs, Memory, Swap, and Disk image size.  The recommended minimum settings are, 4, 12, 1.5, and 32, respectively to ensure you have sufficient harddrive space, memory, and CPUs for running the Docker containers

![Screen Shot 2022-08-11 at 2 00 56 PM](https://user-images.githubusercontent.com/3067369/184207773-fd113d43-f4c4-418b-a54f-6faa20bebc34.png)

*    Select "Filesharing" tab on the left-hand menu under "Advanced"
*    Select the "+" symbol and add your computer's main drive here so Docker can access and write to your computer. For Windows this will probably look like "C:\Users\username". For Macs this will probably look like "/Users/username".

![Screen Shot 2022-08-11 at 2 01 53 PM](https://user-images.githubusercontent.com/3067369/184208021-14b67b40-7635-4dbe-a4a7-9814813cf4b4.png)


***

# 4. Defining docker volumes (2 different options)
   Option 1: Graphically
   * In the Docker desktop app, select the "Volumes" tab on the left-hand menu
   * Click the "Create (+)" button the upper right-hand corner
   * In the popup window, name your volume elmdata and hit "Create"
   * Make another volume called elmoutput

   Option 2: Command Line
   * Open a terminal window on your computer. In Windows, do this by going to the search bar on your bottom task bar and search/select "Windows PowerShell." On a Mac, click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "Terminal", then open the Terminal program.
   * In the terminal window type `docker volume create elmdata` and hit enter
   * In the terminal window type `docker volume create elmoutput` and hit enter
   * You can check that this was successful by opening the docker app and navigating to the "Volumes" tab on the left hand menu. There should be 2 new volumes visible in the table that are called elmdata and elmoutput.

Regardless of whether you followed option 1 or two, your Docker desktop volumes should now look like this: 
![image](https://user-images.githubusercontent.com/72757494/183954471-658aa0f7-95aa-42f7-9db1-0cba9c39f727.png)

***

# 5. Download Docker container
 
* Open a terminal window on your computer. In Windows, do this by going to the search bar on your bottom task bar and search/select "Windows PowerShell." On a Mac, click the magnifying glass on the right side of the menu bar on top of the screen (to open Spotlight search) and type "Terminal", then open the Terminal program.
* In the terminal window type `docker pull fasstsimulation/elm-builds:elm_v2-for-ngee` and hit enter
* Note that this download will take about 10 minutes. If it is going well, your terminal window will show progress with a series of right pointing arrows that extend to the right during each file's download.
![image](https://user-images.githubusercontent.com/72757494/183970263-87cd2459-da07-420e-8496-7b952b710965.png)
* When this download is done, you can check that the container made it into your docker app. Select the "Images" tab in the left-hand menu in Docker. There should be an item that has an name "fasstsimulation/elm-builds" (NAME column) and "elm_v2-for-ngee" (TAG column).
![image](https://user-images.githubusercontent.com/72757494/183972786-a37c5c49-6af4-4f92-b1b6-cdc37c96804a.png)
 

***

*Verity needs to add met data download, aka 
https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Downloading-NGEE-Arctic-Demo-Met-Data*
***

Remaining items on this how-to that Shawn originally listed but verity did not know how to incorporate:
* What terminal(s) to use on different OSs for running docker commands
* Housekeeping
* How to clean up, e.g. docker system prune
