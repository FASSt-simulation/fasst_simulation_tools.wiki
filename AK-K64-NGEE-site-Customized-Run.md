## NGEE-Arctic: K64 simulation example, using data from intensive studies
This example runs a single-pixel ELM v2 simulation at the Kougarok Mile 64 study site, customized with data from intensive studies. Meteorological data are derived from Daily Daymet data downscaled GSWP3 (1980-2014). 

The simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).  

### Quick Start Example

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

**Step 4. Download the met forcing datasets. This only needs to be done once and can be reused for subsequent ELM simulations as long as you maintain the elmdata volume** <br>

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata \
fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```

**Step 5. Run the model using OLMT. This example directly runs OLMT site_fullrun.py** <br>
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput_custom_run:/output \
      fasstsimulation/elm-builds:elm_v2-for-ngee bin/bash -c 'cd /tools/OLMT && python3 ./site_fullrun.py \
      --site AK-K64 --sitegroup NGEEArctic --caseidprefix NGEE \
      --nyears_ad_spinup 200 --nyears_final_spinup 600 --tstep 1 \
      --machine docker --compiler gnu --mpilib openmpi \
      --cpl_bypass --gswp3 --daymet \
      --model_root /E3SM \
      --caseroot /output \
      --ccsm_input /inputdata \
      --runroot /output \
      --spinup_vars \
      --nopointdata \
      --metdir /inputdata/atm/datm7/GSWP3_daymet/cpl_bypass_kougarok \
      --domainfile /inputdata/atm/datm7/GSWP3_daymet/cpl_bypass_kougarok/domain.nc \
      --surffile /inputdata/atm/datm7/GSWP3_daymet/cpl_bypass_kougarok/surfdata.nc \
      --landusefile /inputdata/atm/datm7/GSWP3_daymet/cpl_bypass_kougarok/surfdata.pftdyn.nc \
      && sleep 10 \
      && cd /output/cime_run_dirs/NGEE_AK-K64_ICB20TRCNPRDCTCBC/run \
      && ncrcat --ovr *.h0.*.nc ELM_output.nc \
      && chmod 777 ELM_output.nc'
```

This run is setup as follows: <br>
initial spinup years: 200 <br>
final spinup years: 600 <br>
transient run: 1850-2014, effective 1980-2014 <br>
