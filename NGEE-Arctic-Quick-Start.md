## NGEE-Arctic: US-Brw simulation example

Steps to get started:

1) Install the Docker Engine on your host machine: Install the Docker engine: https://www.docker.com/get-started

2) Open your host machine terminal

3) Pull down the latest version of the basic ELM Docker container, In your terminal run: <br>
```docker pull fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest```

4) Download cpl_bypass met driver data

Define your localhost:docker paths. Replace:

"**host_location**"

with a location on your local machine to store the datasets (~1Gb)

```
export container=fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest
export host_location=/Users/sserbin/Data/testing
export repo=/Users/sserbin/Data/GitHub/fasst_simulation_tools
docker run -t -i --hostname=docker --user $(id -u):$(id -g) -v $host_location:/inputdata \
-v $repo:/scripts $container scripts/met_scripts/ngeearctic/download_elm_singlesite_forcing_data.sh
```

The inputs are: <br>
**container** Name of the container to run; default fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest <br>
**host_location** The host machine location for the met data, e.g. above /Users/sserbin/Data/testing <br>
**repo** The location of this code repo on the host machine to "map in" the scripts to the container

After running the command you should see something like this in your terminal output: <br>

![Screen Shot 2022-05-12 at 3 25 17 PM](https://user-images.githubusercontent.com/3067369/168152948-84d19e21-33e7-4d40-9f68-37ed6a46df23.png)

and then eventually the internal files will be unpacked from the compressed archive file

![Screen Shot 2022-05-12 at 3 28 21 PM](https://user-images.githubusercontent.com/3067369/168153425-cbd46cee-c4e1-4a40-9429-b8d393b7f1c6.png)



5) Build the test case example. This example consists of a series of 3 different bash scripts that are run within the container to setup the case directory on the host side

Define your localhost:docker paths. Replace: <br>

/Users/sserbin/Data/single_point_cesm_input_datasets <br>
/Users/sserbin/scratch/elm_fates <br>

