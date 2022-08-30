## NGEE-Arctic: AK-K64G simulation example 2A

This example 2A runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-modified plant physiological parameter, `flnr`, fraction of leaf nitrogen in Rubisco, for adjusting leaf `Vcmax`.

(1) It will start from an initial restart file from [full-run's spinup stage](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide:-full-run) 

(2) It will modify 'clm_params.nc', in a temporary work directory.

(3) Re-run ELM, using newly-generated 'clm_params.nc'. 

(4) Check Vcmax output in jupyter notebook. 

REPEAT (2)-(4), for purpose to obtain a reasonbly well Vcmax for targetting PFT(s). <br>


### I. Parametering ELM Demo Example 2A


**NOTE**, assuming that you've already done with [AK-K64G Demo Quick Start Guide 2. one year simulation of transient run](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run).

AND, you should have TWO (2) containers, one for running ELM model (but stopped), another for visualizing outputs in jupyter notebook which is active in your internet brower. Such as following:



![Screen Shot 2022-08-30 at 10 11 06 AM](https://user-images.githubusercontent.com/1952960/187459871-aab1798d-a281-400a-b754-8132e5b0ac02.png)
 
**STEP 1. Modifying ELM parameter, `flnr`, for adjusting Vcmax.** <br>


**STEP 2. Re-Run the model of ***`1 year transient simulation`*** using OLMT** <br>


```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_oneyear.sh
```


<br>
<br>

**STEP 3. Visualizing new ELM output variable, VCMAX25TOP, and/or others.** <br>
- Click-open LEFT pannel's scripts folder again.
![Screen Shot 2022-08-30 at 10 37 01 AM](https://user-images.githubusercontent.com/1952960/187466236-7a948b2f-0ea1-4fe7-a657-36d4fc791fc4.png)


***NOTE that:*** That blue-highlighted file, `Plot_ELM_variable.ipynb`, which is going to run in this example with **a few editing**.

<br>
<br>

- Click-open the script file, `Plot_ELM_variable.ipynb`, it shall be showing:
![Screen Shot 2022-08-30 at 10 41 10 AM](https://user-images.githubusercontent.com/1952960/187466985-4ab9f283-bbef-47c6-88bf-ac33e5d90bfe.png)


- THEN, for an example, if click that fast-forward-like button
![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png)
, it will run script in all-steps at once, and will plot ```**GPP**``` by default, for individual PFT(s) if exist(s).

![Screen Shot 2022-08-30 at 11 13 36 AM](https://user-images.githubusercontent.com/1952960/187475343-996749ea-2df8-4e7e-8f42-ee8fab233c41.png)

- Scrolling up to move your mouse pointer to cell `[4]`, like
<br>
![Screen Shot 2022-08-30 at 11 25 58 AM](https://user-images.githubusercontent.com/1952960/187477648-d77c02fe-60ee-4cf3-bcaf-7f6dcbfa7cd5.png)

<br>

- By clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```VCMAX25TOP```, Canopy Top Vcmax at 25 degree C:  
<br>

![Screen Shot 2022-08-30 at 11 39 38 AM](https://user-images.githubusercontent.com/1952960/187480757-97bd0651-8d57-4194-b275-aed5ce2564f3.png)

<br>


- AND, then Clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, it will plot like following:
![Screen Shot 2022-08-30 at 11 27 54 AM](https://user-images.githubusercontent.com/1952960/187478127-609ef34f-2921-4de3-aa63-d0bbf0737ccd.png)

