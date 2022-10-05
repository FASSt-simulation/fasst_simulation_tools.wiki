## NGEE-Arctic: AK-K64G simulation example 2 - parameterization

This example 2B runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located, Using user-modified plant physiological parameter, `slatop`, Specific Leaf Area (SLA) at top canopy (unit: m2/gC).

(1) It will start from an initial restart file from [full-run's spinup stage](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Running-ELM-for-NGEE-Arctic-Field-Sites-using-OLMT#option-2-regular-run-2-hours-per-site), but with option ``` --site_name=kougarok```
 

(2) It will modify `clm_params.nc`, and Customize ELM outputs in `user_nl_elm`, in a temporary work directory.

(3) Re-run ELM, using newly-generated `clm_params.nc` and `user_nl_elm`. 

(4) Check a couple of ELM output variables, e.g. `LAI`, `LEAFC`, etc., in jupyter notebook. 



### I. Parametering ELM Demo Example A


**NOTE**, assuming that you've already done with [AK-K64G Demo Quick Start Guide 2. one year simulation of transient run](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run).

AND, you should have TWO (2) containers, one for running ELM model (but stopped), another for visualizing outputs in jupyter notebook which is active in your internet brower. Your laptop layout should be in some ways like following:

***TWO Terminal windows:*** <br>


<img width="1262" alt="Screen Shot 2022-08-30 at 12 29 14 PM" src="https://user-images.githubusercontent.com/1952960/187508089-79e8d70d-03ee-4078-94ed-8a30b8250226.png">


***ELM visualizing Jupyter notebook in internet brower & Docker App:*** <br>
![Screen Shot 2022-08-30 at 12 29 14 PM (2)](https://user-images.githubusercontent.com/1952960/187508344-d960c6bf-bba6-423e-8f83-f9f68f5c1e60.png)




 
**STEP 1. Modifying ELM parameter, `slatop`, Specific Leaf Area at top canopy.** <br>

- If NOT YET, Click Jupyter Notebook for visualizing's Left Panel Folder brower, and Click open folder `work/kougarok`, and one of files for ELM parameters, `clm_params.txt`, like following:

<img width="1153" alt="Screen Shot 2022-09-05 at 4 25 25 PM" src="https://user-images.githubusercontent.com/1952960/188509912-8cf5506a-da5f-4b80-b47b-754202ae08cf.png">


***NOTE*** that, in this Demo, we will aslo show how to customize `user_nl_elm`, for output variable `LEAFC`, leaf biomass C, which originally not meant to output, as shown in STEP 2.

- Scrolling down the file `clm_params.txt` to `Line 170-172` (shown in shaded), where are the header information of parameter `slatop`. <br>

![Screen Shot 2022-08-30 at 4 38 15 PM](https://user-images.githubusercontent.com/1952960/187538754-72f42138-40e7-43db-86f4-62a4d835801c.png)


- Further Scrolling down to `Line 1327-1329` (shown in shaded are the 12th and 13th values for what we're interested in this Demo).

![Screen Shot 2022-08-30 at 4 45 17 PM](https://user-images.githubusercontent.com/1952960/187539899-f1dd1f98-781f-495e-a390-f39ac56d2058.png)


- For an example, modify default value of `0.03` of the `13th (c3_arctic_grass)`, to `0.0165` (m2/gC leaf), i.e. thicker leaf per biomass. 

***NOTE:*** this value here is totally assumed, implying USER should obtain its real value from field/lab works or literature studies. 

<img width="1152" alt="Screen Shot 2022-09-05 at 4 31 02 PM" src="https://user-images.githubusercontent.com/1952960/188510067-69a55e60-897a-4bfb-ae41-920e30751165.png">

***NOTE*** that Jupyter Notebook text editor will automatically save this modified `clm_params.txt` file. For sure, you may click open menu `File` and chose `save text` to save your change(s).

![Screen Shot 2022-08-30 at 3 01 23 PM](https://user-images.githubusercontent.com/1952960/187521042-2e94c1a2-19c0-4116-afca-5102492627ef.png)

***AND***, this modified `clm_params.txt` will be converted back to overwrite `clm_params.nc` when running OLMT example script in STEP 3 of this Demo.

<br>

**STEP 2. Add ELM output of `LEAFC` into `user_nl_elm`, which will control ELM's actual output variable list.** <br>

- Click-open file `user_nl_elm` in folder /work/kougarok, which had already customized but NO leaf biomass output originally, as shown:

![Screen Shot 2022-08-30 at 5 05 16 PM](https://user-images.githubusercontent.com/1952960/187543126-db620a69-308d-4543-b9cc-3c1e14bd928a.png)

<br>

- Add `LEAFC` (separated by comma) into the list. NOTE again the file will be automactically saved, but you may manully save it for sure.

<img width="1155" alt="Screen Shot 2022-09-05 at 4 34 24 PM" src="https://user-images.githubusercontent.com/1952960/188510359-5df35edc-5e5b-4c70-83fc-6bb81e665795.png">



**STEP 3. Re-Run the model of ***`1 year transient simulation`*** using OLMT** <br>

- Before re-run, let's have a look at `TLAI` from default run, [AK-K64G Demo Quick Start GUIDE 2](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2:-one-year-simulation-of-transient-run).

<img width="1153" alt="Screen Shot 2022-09-05 at 5 03 16 PM" src="https://user-images.githubusercontent.com/1952960/188512460-183b8eb4-cef3-46fd-8b24-b2ac1048c9d7.png">
- In one of Terminal (for running ELM docker container), Type the following command, OR, copy/paste it:

```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee_multiarch /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1
```

<br>

OR, by pressing `UP-ARROW` key one time (to get the same command as used before), as following:

<img width="869" alt="Screen Shot 2022-09-05 at 4 51 44 PM" src="https://user-images.githubusercontent.com/1952960/188511483-d083c8ec-0983-4679-8e8a-c71927851492.png">

<br>
<br>

**STEP 4. Visualizing newly-simulated ELM output variable, `TLAI`, `LEAFC`, and/or others.** <br>

- AFTER STEP 3 (re-run) finished, Click-open UPPER Tab `Plot_ELM_variable.ipynb` file again. And move starting cell to `[1]`.

![Screen Shot 2022-08-30 at 3 21 30 PM](https://user-images.githubusercontent.com/1952960/187525780-63878a29-e6c8-47f5-90bb-0295e8623515.png)



- THEN, click that `restart the kernel & run all cells` button, ![image](https://user-images.githubusercontent.com/1952960/187474905-b5704c79-174c-4c1d-8467-00bb6a8e7ffd.png)
, it will run script in all-steps at once, and will plot ```**GPP**``` by default, for individual PFT(s) if exist(s).

- Scrolling up to move your mouse pointer to cell `[4]`, and clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```TLAI```, total leaf area index:  
<br>

<img width="1281" alt="Screen Shot 2022-08-30 at 10 49 12 PM" src="https://user-images.githubusercontent.com/1952960/187582685-ce62770e-a3d6-409c-b807-53f4bf93ed01.png">

<br>


- AND, then Clicking open menu `Run`, and clicking `Run Selected Cell and All Below`:

<img width="1151" alt="Screen Shot 2022-09-05 at 5 11 55 PM" src="https://user-images.githubusercontent.com/1952960/188512893-dfc727c1-a4bc-41de-a0d2-187449631c34.png">


THEN, it will plot like following:

<img width="1151" alt="Screen Shot 2022-09-05 at 4 44 40 PM" src="https://user-images.githubusercontent.com/1952960/188511100-d43e81ee-81dc-490f-9c85-8a0be2b5310a.png">

<br>

FOR `LEAFC`, we can do similarly to show as following: <br>

<img width="1153" alt="Screen Shot 2022-09-05 at 4 48 05 PM" src="https://user-images.githubusercontent.com/1952960/188511288-48f081c6-eea4-4f45-86bf-712a9171322d.png">

<br>

**REPEAT STEP 1 - 4, to obtain reasonably well LAI and leaf biomass for this `13th` (c3_arctic_grass) PFT. THEN changing other concerned PFT(s).** <br>

**FINALLY**, save modified `clm_params.nc` into your file systems, like following (back to Docker App)
<img width="1157" alt="Screen Shot 2022-08-30 at 11 05 45 PM" src="https://user-images.githubusercontent.com/1952960/187813603-aae2a1c5-4a4c-4a8b-bb41-4394da19b6b2.png">

<br>
<br>

### [Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)