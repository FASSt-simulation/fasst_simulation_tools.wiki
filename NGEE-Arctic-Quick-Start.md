## NGEE-Arctic: US-Brw simulation example

Steps to get started:

**1)** Install the Docker Engine on your host machine: Install the Docker engine: https://www.docker.com/get-started

**2)** Open your host machine terminal

**3)** Pull down the latest version of the basic ELM Docker container, In your terminal run: <br>
```docker pull fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest```

**4)** Download cpl_bypass met driver data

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


**5)** Build the test case example. This example consists of a series of 3 different bash scripts that are run within the container to setup the case directory on the host side

Define your localhost:docker paths. Replace: <br>

```
export container=fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest
export host_input_data=/Users/sserbin/Data/single_point_cesm_input_datasets
export host_output_dir=~/scratch/elm_testruns
export repo=/Users/sserbin/Data/GitHub/fasst_simulation_tools
```

Also define your run settings below. Then past the command into your terminal to setup a case

```
docker run -t -i --hostname=docker --user $(id -u):$(id -g) -v $host_input_data:/inputdata \
-v $repo:/scripts -v $host_output_dir:/output $container /scripts/./1x1pt_US-Brw_elm_ad_spinup_cpl_bypass.sh --case_root=/output \
--site_name=1x1pt_US-Brw --start_year='0001-01-01' --num_years=250 --num_rest_years=5 --output_vars=/scripts/output_vars_2.txt \
--output_freq=FAST --compset=ICB1850CNPRDCTCBC --rmachine=docker
```

This will be a AD spinup case starting on 0001-01-01, running for 250 years, and providing a restart file every 5 years.
The case will be built using the ICB1850CNPRDCTCBC cpl_bypass compsent 

Run the AD spinup case
```
docker run -t -i --hostname=docker --user $(id -u):$(id -g) -v /Users/sserbin/Data/single_point_cesm_input_datasets:/inputdata \
-v ~/scratch/elm_testruns:/output fasstsimulation/elm-builds:release-v1.2.0_ngeearctic-latest \
/bin/sh -c 'cd /output/1x1pt_US-Brw_ELM_ICB1850CNPRDCTCBC_ad_spinup && ./case.submit'
```

**6)** Run the test case example.

Replace 1x1pt_US-Brw.ELM.I1850CNPRDCTCBC.1648738374 with the folder name created in step 5 <br>

Then past the command below into your terminal to start the run <br>

```
docker run -t -i --hostname=docker --user $(id -u):$(id -g) -v /Users/sserbin/Data/single_point_cesm_input_datasets:/inputdata \
-v ~/scratch/ctsm_fates:/output test_ngee_elm /bin/sh -c 'cd /output/1x1pt_US-Brw.ELM.I1850CNPRDCTCBC.1648738374/ && ./case.submit'
```
