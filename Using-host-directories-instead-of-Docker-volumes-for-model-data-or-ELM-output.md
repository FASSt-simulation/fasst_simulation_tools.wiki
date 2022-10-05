## Using a host directory to store the required ELM input data (i.e. met forcing, surface files, parameter files, etc)

* Create a local directory on the host computer to contain the met forcing data by running this code in your terminal
`mkdir -p ~/elmdata`
Note that the terminal window will spit back an address for this new folder that looks like this

![image](https://user-images.githubusercontent.com/72757494/193111152-8d6d0463-6772-4897-9ceb-a11e2c7d63cf.png)

* Download the data to this location by typing the following code BUT you will need to modify the folder location to match the address on you computer where the folder elmdata lives that showed up when you ran the above command (Ie, remove and replace C:/Users/vsi/scratch/) <br>
```
docker run -t -i --hostname=docker --user modeluser -v C:/Users/vsi/scratch/elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/download_elm_singlesite_forcing_data.sh
``` 

* If this is working you will see lot of lines of code ending in .nc flash by <br>
* The download will pause at one point and ask if you want to replace or a file. Hit y and enter <br>
* When you are done, the last line on the terminal will read *** DONE*** <br>
* Navigate to the elmdata folder on your computer and check that it is full of data (should be ~1.2GB in size)
<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)
