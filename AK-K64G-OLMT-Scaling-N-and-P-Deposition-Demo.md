# Draft - note: these results seem to suffer quite badly if the spinup isn't long enough. Trying again with 200/600/10
Might also take a little bit longer of a transient run.

ELM requires time series of nitrogen (N) and phosphorus (P) deposition from the atmosphere, in addition to the meteorological time series. Atmospheric deposition of N and P is an important source of these nutrients to vegetation, and in this example, we'll demonstrate how OLMT can be used to look at sensitivity of ELM to changes in these deposition rates.

### Example cases doubling N and P deposition

#### Case 0: Control case to compare against perturbed cases.

First, we run a case with no changes to the N and P deposition data to use as a comparison with the other cases. If you have already run a case for Kougarok using [these instructions](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT). If you're not sure if you've run this case, you could always run the following to ensure you have the control case:

```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/OLMT_docker_example.sh --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600 --transient_years=10
``` 

#### Case 1: Double N deposition
In the first case, we double only N deposition, leaving P deposition unchanged. The perturbation starts 5 years into the transient run, e.g., on 1855-01-01:
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/OLMT_docker_example.sh --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600 --transient_years=10 --scale_ndep=2.0 --startdate_scale_ndep=18550101 --case_prefix=double_Ndep
``` 

#### Case 2: Double P deposition
In the second case, we double only P deposition, leaving N deposition unchanged. The perturbation starts 5 years into the transient run, e.g., on 1855-01-01:
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/OLMT_docker_example.sh --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600 --transient_years=10 --scale_pdep=2.0 --startdate_scale_pdep=18550101 --case_prefix=double_Pdep
```

#### Case 3: Double both N and P deposition
In the final case, we double both N and P deposition, showing the combined effects of doubling both deposition rates. The perturbation starts 5 years into the transient run, e.g., on 1855-01-01:
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /scripts/OLMT_docker_example.sh --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600 --transient_years=10 --scale_pdep=2.0 --startdate_scale_pdep=18550101 --scale_ndep=2.0 --startdate_scale_ndep=18550101 --case_prefix=double_NPdep
```

#### Visualizing results:


#### Your turn:
1. In this case we've increased N and P deposition, but what about if N and P deposition were lower? Try running cases where N and P deposition were halved instead of doubled. Be sure to also change the `--case_prefix` argument or you will lose your work!

### Analyzing results:

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)