## Run an ELM ensemble simulation using OLMT at the AK K64G (Kougarok) study site

This demo illustrates how to execute a single-pixel ELM v2 simulation at an NGEE-Arctic study site (i.e. Utqiagvik, Council, Kougarok, Teller). This example illustrates how to configure, run, edit then re-run ELM ensemble simulations. We will start with the Kougarok site but the same approach can be used at any of the four main sites (i.e. Utqiagvik, Council, Kougarok, Teller). The initial demo will demonstrate how to run a shorted ensemble experiment as well as how to setup a proper ensemble simulation that you can run at a later time.  As usual, the simulations are controlled by a wrapper script that utilizes the Offline Land Model Testbed, developed and maintained by Dan Ricciuto ([ricciutodm@ornl.gov](mailto:ricciutodm@ornl.gov)). OLMT controls the creation, configuration, and execution of each ensemble simulation. At the completion of each simulation, the wrapper calls the "ncrcat" command to concatenate all transient simulation years and model variables into a new output file called "ELM_output.nc" within each ensemble member directory. Once complete, the ensemble output will be analyzed in a Jupyter notebook using the provided Jupyter-Lab container environment.

### Part 1: Running a short ensemble simulation to demonstrate setting up, running, and viewing ensemble output
* First, you will need to download the ELM container designed to run ensembles. You can copy and paste the following code in your terminal window
```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee-serial_multiarch
```

* To perform a quick ensemble, you can copy and paste the following code in your terminal window
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee-serial_multiarch /scripts/OLMT_ens_docker_example.sh --site_name=kougarok --ad_spinup_years=10 --final_spinup_years=20 --transient_years=5 --num_ens=10 --num_groups=4
```

<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)