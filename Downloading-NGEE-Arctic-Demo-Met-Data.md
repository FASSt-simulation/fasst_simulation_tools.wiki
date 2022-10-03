## Instructions for download the NGEE-Arctic met forcing data

Before running the download script, the user needs to define where they would like to download the data, on the ```host``` (i.e. explicitly in your local disk space) directly, OR, in a Docker volume.  The recommended approach is to create a new Docker volume called "elmdata" and saving the met forcing data in that volume.

e.g.

#### Create a Docker volume
```
docker volume create elmdata
```
 
#### Run the download script provided in the ELM Docker container
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/download_elm_singlesite_forcing_data.sh
```

The script should download the driver data into the "elmdata" Docker volume

Initially you will see the script download the "master.zip" file from GitHub
![Screen Shot 2022-10-03 at 11 09 00 AM](https://user-images.githubusercontent.com/3067369/193612069-a19b2179-d38e-4d36-928a-278e08b16b59.png)

After this step, it will extract all of the data into the proper directory structure for using with ELM
![Screen Shot 2022-10-03 at 11 10 15 AM](https://user-images.githubusercontent.com/3067369/193612350-f3a98013-f466-4cd9-8f38-18481fae7b61.png)

Finally, once complete you will see the script print *** DONE ***. At that point, you are ready to run ELM simulations!  Note: you may see some messages saying "tar: Ignoring unknown extended header keyword ". You can ignore those warnings.

![Screen Shot 2022-10-03 at 11 11 49 AM](https://user-images.githubusercontent.com/3067369/193612815-1353d6ae-b07c-421f-baa2-4e20db396b0f.png)


<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)
