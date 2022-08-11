placeholder

need to use the serial version
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee-serial

A very short spinup example (not recommended for a science run)
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v \
/Users/sserbin/scratch/elm_testruns:/output \
-v /Users/sserbin/Data/GitHub/fasst_simulation_tools/elm_scripts/ngeearctic_elm_scripts/olmt_scripts:/scripts \
-v ~/Data/GitHub/OLMT:/tools/OLMT fasstsimulation/elm-builds:elm_v2-for-ngee-serial \
/scripts/ngeearctic_ensemble_example_[docker.sh](http://docker.sh/) --site_name=kougarok --ad_spinup_years=10 --final_spinup_years=20 \
--num_ens=6 --num_groups=4
```

A longer example with a reasonable spinup length
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v /Users/sserbin/scratch/elm_testruns:/output \
-v /Users/sserbin/Data/GitHub/fasst_simulation_tools/elm_scripts/ngeearctic_elm_scripts/olmt_scripts:/scripts \
-v ~/Data/GitHub/OLMT:/tools/OLMT fasstsimulation/elm-builds:elm_v2-for-ngee-serial \
/scripts/ngeearctic_ensemble_example_[docker.sh](http://docker.sh/) --site_name=kougarok --ad_spinup_years=200 --final_spinup_years=600 \
--num_ens=6 --num_groups=4
```



![Screen Shot 2022-08-11 at 2 40 47 PM](https://user-images.githubusercontent.com/3067369/184215143-565fafc5-7877-4a6d-96b1-29aca0e7b63f.png)

