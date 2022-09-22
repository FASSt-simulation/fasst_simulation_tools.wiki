## NGEE-Arctic: AK-K64G simulation example 2
This example 2 runs a single-point, extracted from half-degree Global data, ELM v2 simulation, within which NGEE Kougarok Mile 64 study site located. 

(1) It will start from an initial restart file from [full-run's spinup stage](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide:-full-run) 

(2) It will copy 4 default ELM point input files, namely 'domain.nc', 'surfdata.nc', 'surfdata.pftdyn.nc', and 'clm_parameters.nc', to a temporary work directory for purpose of user modification.

(3) The model run will output user-specified variables and for individual PFT if variable(s) are for plants. An example user namelist for such a purpose is in the temporary work directory as well. 

(4) Once again, the simulation is setup and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto (ricciutodm@ornl.gov).

(5) ***Keep in mind*** that this demo is configured with ELM default input data of one half-degree grid which NGEE KM64 Site located within. AND you may notice that simulations would not be good if comparing to site-level observations. 

**FIELD/LAB Researchers** can contribute a lot to make model reasonably well.

### I. Quick Start Example 2

**NOTE** IF NOT YET, please do Step 1 ~ 4 as in [AK-K64G Demo Quick Start Example](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide#quick-start-example)


**Step 1. Create docker volume named "elmwork"** <br>

```
docker volume create elmwork
```

***OR,***
If you started Docker Desktop APP, it may be done like shown in following, by clicking upper-right corner button ```create+```:

<img width="1004" alt="Screen Shot 2022-08-29 at 10 59 39 PM" src="https://user-images.githubusercontent.com/1952960/187345551-9bdc8457-4719-41ed-b6c3-a111d558c872.png">

<br>
<br>

**Step 2. Run the model of ***`1 year transient simulation`*** using OLMT** <br>

* This example uses the built-in example script ```OLMT_docker_transient_nyears.sh``` to setup the simulation for the AK-64G (Kougarok ELM grid) and set the options including:

 - Prior to OLMT, a few point ELM site input data including parameter files are copied into a work directory for purpose of modification.

 - the number of transient simulation years, one year;

 - using an initial restart file from spinup stage.


```
docker run -t -i --hostname=docker --user=modeluser -v elmdata:/inputdata/ -v elmoutput:/output/ -v elmwork:/tmp/ fasstsimulation/elm-builds:elm_v2-for-ngee /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh --transient_years=1
```

<br>

***NOTE:*** ` /bin/bash /tools/OLMT/examples/site_fullrun_docker_transient_nyears.sh` can have 3 options:

(1) `--transient_years=*` or `-trsy=*` : for user-provided transient run years from 1850, by default 10 (i.e. 1850-1859). Full transient run is 165 (i.e. from 1850 - 2015).

(2) `--init_ncfile=*` or `-finit=*` : for user-provided restart initial file, including full path. By default is `/tools/OLMT/examples/site_fullrun_docker_tr_demo_ini.nc`, which is provided for `AK-K64G` transient run as an example. 

If you've already run following [AK-K64G Demo Quick Start Guide](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide), you can set this option, like `-finit=/output/cime_run_dirs/OLMT_AK-K64G_ICB1850CNPRDCTCBC/run/OLMT_AK-64G_ICB1850CNPRDCTCBC.elm.h0.0601-01-01-00000.nc`

(3) `--site_name=*` or `-sn=*` : for user-provided NGEE Arctic site name, one of `kougarok` (default), `council`, `teller`, or `beo`. Other than default (kougarok), it must be used together with option (2), for an example, like `-finit=/output/cime_run_dirs/OLMT_AK-BEOG_ICB1850CNPRDCTCBC/run/OLMT_AK-BEOG_ICB1850CNPRDCTCBC.elm.h0.0601-01-01-00000.nc`, with `--site_name=beo` for NGEE-Arctic site `Utqiagvik` (beo stands for Barrow Ecological Observatory, a long-term ecological study sites outside Utqiagvik, AK).


<br>

### II. Visualizing elm outputs in jupyter notebook

***NOTE:*** 
       
(1) assuming you've already installed Docker and its Desktop App.

(2) assuming you've already had 'fasstsimulations/fasst_simulation_tools' docker pulled as shown [here](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab-(AK-K64G-Example)#step-1-download-docker-image-of-fasst_simulation_tools). And better (but not necessary) have practiced with [example here](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab-(AK-K64G-Example)).

<br>

**STEP 1. (OPTIONAL) inspecting ELM run results in Docker Desktop App.** <br>

 - Click to open 'elmoutput', and then click UPPER/LEFT Tab ```DATA```, under which ELM output directories will show like following, if unfolded:

***NOTE:*** the slightly-whiten file ```My_AK-K64G_ICB20TRCNPRDCTCBC.elm.h0.1850-01-01-00000.nc``` is elm output for year 1850, and 'ELM_output.nc' by default will be for visualizing.
![Screen Shot 2022-08-30 at 9 38 07 AM](https://user-images.githubusercontent.com/1952960/187452053-6d333c28-4365-4042-a421-11177940c372.png)

 - Click left-pannel 'Volume' and then click to open 'elmwork', and then click UPPER/LEFT Tab ```DATA```, under which in folder `kougarok`, a few files will show like following, if unfolded. Later we will try to modify some in jupyter notebook:

![Screen Shot 2022-08-30 at 9 42 12 AM](https://user-images.githubusercontent.com/1952960/187452942-901c231a-0910-4a99-b605-4ec87426b297.png)
 

<br>
<br>

**STEP 2. Launch/run docker 'fasst_simuation_tools'.** <br>

***In a NEW Terminal***, type the following command (OR, when you moving mouse pointer over the following, a 'copy' ibutton will show up and click it to copy, and then Paste it into Terminal):
```
docker run -t -i -v elmoutput:/home/jovyan/output/ -v elmwork:/home/jovyan/work/ -p 8888:8888 fasstsimulation/fasst_simulation_tools:fasst_jupyterlab_3.3.2
```

<br>

***if successful***, the following message will show in your terminal window,
<img width="813" alt="Screen Shot 2022-08-30 at 10 06 25 AM" src="https://user-images.githubusercontent.com/1952960/187459010-bbfe94b3-1886-4eb7-939e-8483178c93d0.png">


<br>

***AS hinted***, do one of 3 methods to lanuch jupyter notebook, e.g. copy the last line with `http:// ` into YOUR internet browser. The following will be showing, maybe slightly different in yours. AND thereforward you're going to do visiualization in this browser windows.
![Screen Shot 2022-08-30 at 10 11 06 AM](https://user-images.githubusercontent.com/1952960/187459871-aab1798d-a281-400a-b754-8132e5b0ac02.png)

<br>

OR, ***FROM Docker Desktop APP***, 

- navigate to LEFT 'Containers', right-click the right column of 'ACTIONS' 3 vertical dots, of IMAGE 'fasstsimulation/fasst_simulation_tools' with STATUS 'Running'. It will show a few actions, like

<img width="1166" alt="Screen Shot 2022-09-22 at 1 22 14 PM" src="https://user-images.githubusercontent.com/1952960/191813385-bc9199eb-678e-4b87-82da-e1f618eff082.png">

- Click `View details`, will show like:

 
<img width="1162" alt="Screen Shot 2022-09-22 at 1 22 36 PM" src="https://user-images.githubusercontent.com/1952960/191813791-4902631f-b909-48d2-ac9c-49275347837f.png">


The bottom line with `http://` is clickable. By Clicking it will open in your internet brower.

<br>

**STEP 3. Visualizing specified ELM output variable of customized starting/ending years.** <br>
- Click-open LEFT pannel's scripts folder.
![Screen Shot 2022-08-30 at 10 37 01 AM](https://user-images.githubusercontent.com/1952960/187466236-7a948b2f-0ea1-4fe7-a657-36d4fc791fc4.png)


***NOTE that:*** That blue-highlighted file, `plot_ELM_variable.ipynb`, which is going to run in this example with **a few editing**.

<br>
<br>

- Click-open the script file, `plot_ELM_variable.ipynb`, it shall be showing:
<img width="1274" alt="Screen Shot 2022-09-22 at 1 38 22 PM" src="https://user-images.githubusercontent.com/1952960/191819328-e7ea8d9b-f015-4d87-90c5-3542aff6d024.png">


<br>

NOTE: pay attention to the upper bar with a few useful buttons, like 
![image](https://user-images.githubusercontent.com/1952960/191819577-4783388e-f22c-437a-abd1-1b4c40f17391.png)


AND, Click that fast-forward button, it will run script for current simulations in `elmoutput`, and pick the first one and plot default variable, GPP. Scrolling down to bottom, you will see:

<img width="1158" alt="Screen Shot 2022-09-22 at 2 09 32 PM" src="https://user-images.githubusercontent.com/1952960/191820732-6ecf7698-50cb-4ab1-9114-5ab4764046be.png">

<br>

FOR better view, you may right-click the image, and a few actions available for you, e.g. copy ouptput, create new view for this output, etc. 

<img width="1165" alt="Screen Shot 2022-09-22 at 1 44 10 PM" src="https://user-images.githubusercontent.com/1952960/191821710-a39ff90d-0d6a-4b8f-8fec-45e71c527f24.png">


For an example, by clicking `Create New View for Output`,

<img width="845" alt="Screen Shot 2022-09-22 at 2 18 21 PM" src="https://user-images.githubusercontent.com/1952960/191822137-ba49fb9a-58f7-4380-81cc-9392b073a80c.png">

<br>

- ***Choose or EDIT*** a few things, e.g. Case, Output file, Variable, starting/ending year, ... :

***REMEMBER*** that elm run above only for 1 year, with output path of `/output/cime_run_dirs/My_AK-K64G_ICB20TRCNPRDCTC/run/`, file name of `My_AK-K64G_ICB20TRCNPRDCTC.elm.h0.1850-01-01-00000.nc`, `ELM_output.nc`, etc. 

(1) ELM case. <br>

Scrolling up to Cell [3], you will see:

<img width="1162" alt="Screen Shot 2022-09-22 at 1 45 20 PM" src="https://user-images.githubusercontent.com/1952960/191825067-7fbdcbd1-aa3e-4c66-a48b-a480f3adfa5e.png">


The CASE name is ```My_AK-K64G_ICB20TRCNPRDCTC```. If you have multiple runs done, will be shown if you click the drop-down arrow.


<br>

(2) ELM output file

Further Scrolling down to Cell [5], you will see file name choosing for visualizing:

<img width="1161" alt="Screen Shot 2022-09-22 at 1 45 39 PM" src="https://user-images.githubusercontent.com/1952960/191825223-800524ac-fcf0-4765-b869-d06db495fa63.png">


<br>



(3) ELM output variable

Scrolling down to [8], it will show drop-down box for variable to pick up (By default, GPP),

<img width="1163" alt="Screen Shot 2022-09-22 at 1 46 02 PM" src="https://user-images.githubusercontent.com/1952960/191825869-feb26efc-647e-4132-a8fd-30110ff38e60.png">


<br>

FOR AN EXAMPLE, Let's choose TLAI (total leaf area index),

<img width="1160" alt="Screen Shot 2022-09-22 at 2 40 52 PM" src="https://user-images.githubusercontent.com/1952960/191826437-25846876-363a-447a-9e41-f019ae5350d5.png">


AND, then click ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, it will plot like following, 

<img width="1158" alt="Screen Shot 2022-09-22 at 1 47 20 PM" src="https://user-images.githubusercontent.com/1952960/191826635-612ce98d-c03f-4046-a7bc-fb60e06e97b5.png">

<br>

***NOTE*** that there are 3 lines of data, each of which is for a PFT in the simulation. Here in this example, site vegetation is composed of 3 PFTs, even-green boreal trees (index 3), deciduous shrubs (index 11) and arctic grasses (index 12).

<br>

THEN, if scrolling down to almost bottom, pay attention to the blue-shaded line:

<img width="836" alt="Screen Shot 2022-09-22 at 1 48 08 PM" src="https://user-images.githubusercontent.com/1952960/191829042-84717ce1-bc42-4b52-add3-d52b2c7fe400.png">

AND change `vardata` portion like following, e.g. for PFT 11:

<img width="858" alt="Screen Shot 2022-09-22 at 1 48 39 PM" src="https://user-images.githubusercontent.com/1952960/191830475-e7da5b2d-f3dd-400f-b891-e36395236c9a.png">


AND, hit that ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar,

<br>

<img width="1158" alt="Screen Shot 2022-09-22 at 1 48 55 PM" src="https://user-images.githubusercontent.com/1952960/191830747-8af99748-b530-4923-86d7-ba0730e1c6f4.png">

<br>

(4) ELM output ***starting/ending*** years. <br> 

SCROLLING up/down to cell just below variable name choosing box, and EDITING starting/ending years for plotting (shown in shade) if simulation longer than one year.
<br>
![Screen Shot 2022-08-30 at 11 02 00 AM](https://user-images.githubusercontent.com/1952960/187473093-c31871d1-5ec5-4d1d-9b0e-5cce699514bb.png)

<br>

So, for this demo, it should be from 1850 to 1850, and showing like following, if putting # in front of default to comment out WHILE adding/edding 2 new lines:

![Screen Shot 2022-08-30 at 11 08 14 AM](https://user-images.githubusercontent.com/1952960/187473623-a5d02730-9ea8-4aa8-9ad8-085061698c37.png)
<br>
<br>
<br>



**STEP 4. Interactively choose a variable, e.g. plant leaf Vcmax, from a dropdown box.** <br>

- Scrolling up to move your mouse pointer to variable name choosing box, like
<br>
![Screen Shot 2022-08-30 at 11 25 58 AM](https://user-images.githubusercontent.com/1952960/187477648-d77c02fe-60ee-4cf3-bcaf-7f6dcbfa7cd5.png)

<br>

- By clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```VCMAX25TOP```, Canopy Top Vcmax at 25 degree C:  
<br>

![Screen Shot 2022-08-30 at 11 39 38 AM](https://user-images.githubusercontent.com/1952960/187480757-97bd0651-8d57-4194-b275-aed5ce2564f3.png)

<br>


- AND, then Clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, it will plot like following:


<img width="1150" alt="Screen Shot 2022-09-05 at 2 13 59 PM" src="https://user-images.githubusercontent.com/1952960/188499761-a175284b-67d4-44f8-9335-939e30275afc.png">




***NOTE***, the above Figure appears only 2 PFTs, but actually 3 PFTs, two of which are exactly same (overlapped).

IF, you'd like to inspect individual PFT, edit cell [8] `vardata`, as following,


<img width="1150" alt="Screen Shot 2022-09-05 at 2 22 22 PM" src="https://user-images.githubusercontent.com/1952960/188500084-5a42540a-e1ad-48ef-99e3-577ad680b5af.png">

`vardata[...,11]` means `VCMAX25TOP` for PFT 11 (indiced from 0). NOTE that in AK-K64G dataset, there're 3 PFTs: 1% needleleaf_evergree_boreal_tree (PFT2), 77% broadleaf_deciduous_boreal_shrub (PFT11), 10% c3_arctic_grass (PFT12). You may want to try other two. 

<img width="1150" alt="Screen Shot 2022-09-05 at 2 22 53 PM" src="https://user-images.githubusercontent.com/1952960/188501020-896519ba-06f7-4172-a292-ad7098a18c69.png">



**AND**, NEXT we will try to modify parameters relevant to VCMAX25TOP, to match up with field measurements IF ANY. [plant Vcmax adjusting via FLNR](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/AK-K64G-Demo-Quick-Start-Guide-2b:--C-Cycle-(adjusting-Vcmax-via-flnr)).



