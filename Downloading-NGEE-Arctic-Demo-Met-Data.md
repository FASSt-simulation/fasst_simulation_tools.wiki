## Instructions for download the NGEE-Arctic met forcing data


e.g. 
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```