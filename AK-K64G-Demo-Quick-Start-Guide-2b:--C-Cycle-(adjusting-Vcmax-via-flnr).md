## NGEE-Arctic: AK-K64G simulation example 2 - Parameterization

This example 2B runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-tuned parameter, `flnr`, Fraction of Leaf Nitrogen in Rubisco, to adjust specific PFT's photosynthesis parameter Vcmax, namely VCMAX25TOP (top canopy Vcmax at 25 degree C ) in ELM.

(1) It will start from an initial restart file from [full-run's spinup stage](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok```

(2) It will modify 'clm_params.nc', parameter file for ELM to read, in a temporary work directory.

(3) Re-run ELM, using newly-generated 'clm_params.nc'. 

(4) Check specified PFT VCMAX25TOP (or GPP/NEP/NEE) output in jupyter notebook. 

REPEAT (2)-(4), for purpose to obtain a reasonbly well GPP simulation for site, or Vcmax if observed. <br>


### I. Parametering ELM Demo Example B


**NOTE**, assuming that 

(1) you've already done with [AK-K64G Demo Quick Start Guide 2. one year simulation of transient run](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run).

AND,
 
(2)you should have TWO (2) containers, one for running ELM model (but stopped), another for visualizing outputs in jupyter notebook which is active in your internet brower. Your laptop layout should be in some ways like in [Parametering ELM Demo Example A](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2a:-Vegetation-(leaf-property-SLA)#i-parametering-elm-demo-example-a)


 
**STEP 1. Modifying ELM PFT's leaf rubisco N fraction, `flnr`, to adjust VCMAX25TOP** <br>

- Click Jupyter Notebook for visualizing's Left Panel Folder brower so that it back to folder work/kougarok, like following:

![Screen Shot 2022-08-30 at 2 04 53 PM](https://user-images.githubusercontent.com/1952960/187510891-bf297cc5-37b7-498c-8a6d-74078fc842e8.png)

- Click open folder `work/kougarok`, and one file, `clm_params.txt`, like following:


![Screen Shot 2022-08-30 at 2 10 26 PM](https://user-images.githubusercontent.com/1952960/187511925-acd6bbb8-3c3e-4490-afbd-1476f16c8f02.png)

***NOTE*** that `clm_params.txt` is an ASCII file converted from `clm_params.nc` which actually read by ELM, and editable in juypter notebook text editor. 

- Scrolling down the file `clm_params.txt` to `Line 375-378` (shown in shade), where are the header information of parameter `flnr`. <br>
![Screen Shot 2022-08-30 at 2 35 19 PM](https://user-images.githubusercontent.com/1952960/187516677-5270a7a1-6455-4fc9-88a9-0f11f97d97d9.png)

- Further Scrolling down to `Line 1104-1129` (shown in shade), where are the PFT names and order for current ELM model.
![Screen Shot 2022-08-30 at 2 39 07 PM](https://user-images.githubusercontent.com/1952960/187517320-97729a55-73e2-48b6-9613-054537cc6cd2.png)

***NOTE*** that Line 1116 and 1117 are two primary PFTs possibly exit in high-latitude region, including Arctic, in default ELM model. **REMEMBER** their orders, 12th and 13th respectively. NEXT we will try to edit the `13th (c3_arctic_grass)` value of parameter `flnr`.

- Further Scrolling down to `Line 1485-1487` (shown in shaded are the 12th and 13th values for what we're interested in this Demo).

![Screen Shot 2022-08-30 at 2 53 10 PM](https://user-images.githubusercontent.com/1952960/187519628-5c14f5f9-4a8c-4d96-ad4d-77dfb853c9fc.png)


- For an example, modify default value of `0.1365` of the `13th (c3_arctic_grass)`, to `0.2365`. 

![Screen Shot 2022-08-30 at 2 56 21 PM](https://user-images.githubusercontent.com/1952960/187520265-dee295d0-d9fb-46aa-8a65-c446b7876e9c.png)

***NOTE*** that Jupyter Notebook text editor will automatically save this modified `clm_params.txt` file. For sure, you may click open menu `File` and chose `save text` to save your change(s).
![Screen Shot 2022-08-30 at 3 01 23 PM](https://user-images.githubusercontent.com/1952960/187521042-2e94c1a2-19c0-4116-afca-5102492627ef.png)

***AND***, this modified `clm_params.txt` will be converted back to overwrite `clm_params.nc` when running OLMT example script in STEP 2 next.

<br>
<br>


**STEP 2. Re-Run the model of ***`1 year transient simulation`*** using OLMT** <br>


- In one of Terminal (for running ELM docker container), Type the following command, OR, copy/paste it:

```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_oneyear.sh --transient_years=1
```

<br>

OR, by pressing `UP-ARROW` key one time (to get the same command as used before), as following:

<img width="754" alt="Screen Shot 2022-08-30 at 3 13 23 PM" src="https://user-images.githubusercontent.com/1952960/187523793-73102d58-2c92-477c-bb52-e70e0bc892b6.png">


<br>
<br>

**STEP 3. Visualizing new ELM output variable, VCMAX25TOP, and/or others.** <br>

- AFTER STEP 2 (re-run) finished, Click-open UPPER Tab `Plot_ELM_variable.ipynb` file again. And move starting cell to `[1]`.

![Screen Shot 2022-08-30 at 3 21 30 PM](https://user-images.githubusercontent.com/1952960/187525780-63878a29-e6c8-47f5-90bb-0295e8623515.png)



- THEN, for an example, if click that `restart the kernel & run all cells` button, ![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png)
, it will run script in all-steps at once, and will plot ```**GPP**``` by default, for individual PFT(s) if exist(s).

- Scrolling up to move your mouse pointer to cell `[4]`, like
<br>
![Screen Shot 2022-08-30 at 11 25 58 AM](https://user-images.githubusercontent.com/1952960/187477648-d77c02fe-60ee-4cf3-bcaf-7f6dcbfa7cd5.png)

<br>

- By clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```VCMAX25TOP```, Canopy Top Vcmax at 25 degree C:  
<br>

![Screen Shot 2022-08-30 at 11 39 38 AM](https://user-images.githubusercontent.com/1952960/187480757-97bd0651-8d57-4194-b275-aed5ce2564f3.png)

<br>


- AND, then Clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, 

OR, Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`:

![Screen Shot 2022-08-30 at 3 42 08 PM](https://user-images.githubusercontent.com/1952960/187528910-764eedb7-edd9-4577-9c02-58db09b81846.png)



THEN, it will plot like following:

![Screen Shot 2022-08-30 at 3 37 59 PM](https://user-images.githubusercontent.com/1952960/187528120-a55b68b0-f542-44c1-a43b-2a43a24de489.png)


***YOU may notice*** what have changed, comparing to default run shown in [the previous Demo](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run#ii-visualizing-elm-outputs-in-jupyter-notebook).

<br>
<br>

**REPEAT STEP 1 - 3, to obtain reasonably well VCMAX for this `13th` (c3_arctic_grass) PFT. THEN changing other concerned PFT(s).** <br>

**FINALLY**, save modified `clm_params.nc` into your file systems, like following (back to Docker App)
<img width="1157" alt="Screen Shot 2022-08-30 at 11 05 45 PM" src="https://user-images.githubusercontent.com/1952960/187813603-aae2a1c5-4a4c-4a8b-bb41-4394da19b6b2.png">


<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)