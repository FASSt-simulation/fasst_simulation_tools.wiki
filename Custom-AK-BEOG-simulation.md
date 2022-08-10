AK-BEOG (Utqiagvik) simulation: non dynamic PFT (i.e. no landuse change)

Example:

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput_custom_run:/output \
fasstsimulation/elm-builds:elm_v2-for-ngee bin/bash -c 'cd /tools/OLMT && python3 ./site_fullrun.py \
--site AK-BEOG --sitegroup NGEEArctic --caseidprefix OLMT \
--nyears_ad_spinup 20 --nyears_final_spinup 50 --tstep 1 \
--machine docker --compiler gnu --mpilib openmpi \
--cpl_bypass --gswp3 \
--model_root /E3SM \
--caseroot /output \
--ccsm_input /inputdata \
--runroot /output \
--spinup_vars \
--nopointdata \
--nopftdyn \
--metdir /inputdata/atm/datm7/atm_forcing.datm7.GSWP3.0.5d.v2.c180716_NGEE-Grid/cpl_bypass_beo-Grid \
--domainfile /inputdata/share/domains/domain.clm/domain.lnd.1x1pt_beo-GRID_navy.nc \
--surffile /inputdata/lnd/clm2/surfdata_map/surfdata_1x1pt_beo-GRID_simyr1850_c360x720_c171002.nc \
&& sleep 10 \
&& cd /output/cime_run_dirs/OLMT_AK-BEOG_ICB20TRCNPRDCTCBC/run \
&& ncrcat --ovr *.h0.*.nc ELM_output.nc \
&& chmod 777 ELM_output.nc'
```