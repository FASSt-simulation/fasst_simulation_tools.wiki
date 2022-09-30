## Instructions for download the NGEE-Arctic met forcing data

Before running the download script, the user needs to define where they would like to download the data, on the host directly or in a Docker volume.  The recommended approach is to create a new Docker volume called "elmdata" and saving the met forcing data in that volume.

e.g.

#### Create a Docker volume
```
docker volume create elmdata
```
 
#### Run the download script provided in the ELM Docker container
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```

If you are using the ARM64 version of the ELM model, please change the name of the container to "elm_v2-for-ngee_arm64":
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee_arm64 /scripts/download_elm_singlesite_forcing_data.sh
```


The script should download the driver data into the "elmdata" Docker volume

<br>

#### Advanced: Selecting a custom data directory on the host computer

##### Create a local directory on the host computer to contain the met forcing data
e.g. 
```
mkdir -p ~/scratch/elmdata
```

##### Run the download script provided in the ELM Docker container. Replace "elmdata" with the new path
```
docker run -t -i --hostname=docker --user modeluser -v ~/scratch/elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```

The script should now download the driver data into the directory located on the host computer

![Screen Shot 2022-08-11 at 9 10 14 AM](https://user-images.githubusercontent.com/3067369/184140969-42694d71-91e1-4c7e-a925-187c3001a441.png)

<br>
<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)
