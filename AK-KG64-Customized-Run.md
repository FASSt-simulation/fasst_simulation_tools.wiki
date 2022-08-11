## NGEE-Arctic: KG64 simulation example
This example runs a single-pixel ELM v2 simulation at the Kougarok Mile 64 study site. The simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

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

**Step 5. Run the model using OLMT. This example using the built-in script OLMT_docker_example.sh** <br>
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput_custom_run:/output \
      fasstsimulation/elm-builds:elm_v2-for-ngee bin/bash -c 'cd /tools/OLMT && python3 ./site_fullrun.py \
      --site AK-K64G --sitegroup NGEEArctic --caseidprefix OLMT \
      --nyears_ad_spinup 20 --nyears_final_spinup 50 --tstep 1 \
      --machine docker --compiler gnu --mpilib openmpi \
      --cpl_bypass --gswp3 \
      --model_root /E3SM \
      --caseroot /output \
      --ccsm_input /inputdata \
      --runroot /output \
      --spinup_vars \
      --nopointdata \
      --metdir /inputdata/atm/datm7/atm_forcing.datm7.GSWP3.0.5d.v2.c180716_NGEE-Grid/cpl_bypass_kougarok-Grid \
      --domainfile /inputdata/share/domains/domain.clm/domain.lnd.1x1pt_kougarok-GRID_navy.nc \
      --surffile /inputdata/lnd/clm2/surfdata_map/surfdata_1x1pt_kougarok-GRID_simyr1850_c360x720_c171002.nc \
      --landusefile /inputdata/lnd/clm2/surfdata_map/landuse.timeseries_1x1pt_kougarok-GRID_simyr1850-2015_c180423.nc \
      && sleep 10 \
      && cd /output/cime_run_dirs/OLMT_AK-K64G_ICB20TRCNPRDCTCBC/run \
      && ncrcat --ovr *.h0.*.nc ELM_output.nc \
      && chmod 777 ELM_output.nc'
```

This run is setup as follows: <br>
initial spinup years: 20 <br>
final spinup years: 50 <br>
transient run: 1850-2015 <br>
