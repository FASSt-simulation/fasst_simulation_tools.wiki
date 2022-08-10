
# 1. Download the docker desktop app 
*    This can be found at: https://docs.docker.com/get-docker/ 
*    Note that this download will likely take 2-3 minutes

# 2. Install Docker desktop on your computer 
*    Note that this will require having administrative privileges on your computer
*    Open the Docker Desktop Installer that you downloaded
*    When prompted, UNCHECK the box "Use WSL 2 instead of hyper-V (recommended)"
   
# 3. Open Docker Desktop app and modify the "resources" options 
*    Go to Setting by opening the gear symbol in the upper right hand corner of the Docker app
*    Select the "Resources" tab on the left-hand menu
*    Select "Filesharing" tab on the left-hand menu under "Advanced"
*    Select the "+" symbol and add your computer's main drive here so Docker can access and write to your computer 
*       For Windows this will probably look like "C:\Users\username"
*       For Macs this will probably look like **XXXXXXXXXXXXXXXXXXXXXXXXXXXXXX**

# 4. Defining docker volumes (2 different options)
   * Option 1: Graphically
      a. In the Docker desktop app, select the "Volumes" tab on the left-hand menu
      b. Click the "Create (+)" button the upper right-hand corner
      c. In the popup window, name your volume elmdata and hit "Create"
      d. Make another volume called elmoutput

*    Option 2: Command Line
      a. Open a terminal window on your computer
         Windows: go to the search bar on your bottom task bar and search/select "Windows PowerShell"
         Mac: **XXXXXXXXXXXXX**
      b. In the terminal window type `docker volume create elmdata`
         You can check that this was successful by opening the docker app and navigating to the "Volumes" tab on the left hand menu. There should be a new volume visible in the table that is called elmdata
      c. In the terminal window type `docker volume create elmoutput`

*    Regardless of whether you followed option 1 or two, your Docker desktop volumes should now look like this: 
![image](https://user-images.githubusercontent.com/72757494/183954471-658aa0f7-95aa-42f7-9db1-0cba9c39f727.png)

# 5. Download Docker containers 


What terminal(s) to use on different OSs for running docker commands

How to download the docker containers for the workshop

Housekeeping
How to clean up, e.g. docker system prune