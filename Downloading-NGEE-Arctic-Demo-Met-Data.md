## Instructions for download the NGEE-Arctic met forcing data

Before running the download script, the user needs to define where they would like to download the data, on the host directly or in a Docker volume.  The recommended approach is to create a new Docker volume called "elmdata" and saving the met forcing data in that volume.

e.g.

#### Create the Docker volume
```
docker volume elmdata
```
 
#### Run the download script provided in the ELM Docker container
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```