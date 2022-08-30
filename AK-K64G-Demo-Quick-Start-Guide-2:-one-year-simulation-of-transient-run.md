## NGEE-Arctic: AK-K64G simulation example 2
This example 2 runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located. 

(1) It will start from an initial restart file from [full-run's spinup stage](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide:-full-run) 

(2) It will copy 4 default ELM point input files, namely 'domain.nc', 'surfdata.nc', 'surfdata.pftdyn.nc', and 'clm_parameters.nc', to a temporary work directory for purpose of user modification.

(3) Once again, the simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

### Quick Start Example 2

**NOTE** Step 1 - 3 optional, if you've already done following AK-K64G Demo Quick Start Example.

**Step 1. Download or update your local copy of the ELM Docker container** <br>

```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee
```

**Step 2. Create docker volume named "elmdata"** <br>

```
docker volume create elmdata
```

**Step 3. Create docker volume named "elmoutput"** <br>

```
docker volume create elmoutput
```

**Step 4. Create docker volume named "elmwork"** <br>

```
docker volume create elmwork
```

***OR,***
If you started Docker Desktop APP, it may be done like shown in following, by clicking upper-right corner button ```create+```:

<img width="1004" alt="Screen Shot 2022-08-29 at 10 59 39 PM" src="https://user-images.githubusercontent.com/1952960/187345551-9bdc8457-4719-41ed-b6c3-a111d558c872.png">

<br>
<br>

**Step 5. Run the model of ***`1 year transient simulation`*** using OLMT** <br>

* This example uses the built-in example script ```OLMT_docker_transient_oneyear.sh``` to setup the simulation for the AK-64G (Kougarok ELM grid) and set the options including:

 - Prior to OLMT, a few point ELM site input data including parameter files are copied into a work directory for purpose of modification.

 - the number of transient simulation years, one year;

 - using an initial restart file from spinup stage.


```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_oneyear.sh
```
