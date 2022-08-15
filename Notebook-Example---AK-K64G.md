# HOW TO run Docker/container of Jupyter NoteBook for Visualizing ELM Output

***NOTE:*** 
       
(1) assuming you've already installed Docker and its Desktop App.

(2) assuming you've already run ELM docker for ngee site, 'kougarok', with SITE-CODE of 'AK-K64G'. Such as following instructions in 
[KG64 Demo run](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/KG64_Demo_Quick_Start#ngee-arctic-kg64-simulation-example)

AND, The outputs are in docker volume named ```elmoutput```. NOTE: you can name whatever volume you'd like.

## **STEP 1. Download** Docker image of 'fasst_simulation_tools'
Open terminal, and type the following (*NOTE:* the docker image is temporary until final version of ```fasstsimulation/fasst_simulation_tools:fasst_jupyterlab_3.3.2``` ready):
```
docker pull fmyuan2021/fasst_simulation_tools:latest
```


## STEP 2. Open Docker Desktop, if installed, and create a Volume for a work directory to save your results.

### Suppose that had already run ELM, and saved all outputs in a docker Volume on disk, named ```elmoutput```, like:
 
<img width="1077" alt="Screen Shot 2022-08-15 at 2 38 18 PM" src="https://user-images.githubusercontent.com/1952960/184696808-f939b489-35e0-4385-bc76-32fccc12b327.png">



### Click to open 'elmoutput', and then click UPPER/LEFT Tab ```DATA```, under which ELM output directories will show like following, if unfolded:
<img width="1146" alt="Screen Shot 2022-08-15 at 2 48 43 PM" src="https://user-images.githubusercontent.com/1952960/184700440-1e26da17-4218-49c0-b0b2-252ebaf06311.png">

**NOTE:** the slightly-whiten file ```ELM_output.nc``` is that merged all outputs,and will be for visualizing.

### NOW, click the most LEFT/UPPER```Volumes``` to back to Volumes panel, and click its UPPER/RIGHT button ```Create+``` to create a new volume, named as 'elmwork', which will be used to store your analysis results.
<img width="1140" alt="Screen Shot 2022-08-15 at 2 54 02 PM" src="https://user-images.githubusercontent.com/1952960/184698055-40d44256-a218-4a66-8192-e0b4ab679eba.png">
 

**AND,** you then should see the following:
<img width="1137" alt="Screen Shot 2022-08-15 at 2 54 18 PM" src="https://user-images.githubusercontent.com/1952960/184700729-6dbe1835-1f92-41eb-87c5-ea04fc6f0228.png">



## STEP 3. Launch/run docker 'fasst_simuation_tools' 

**In Terminal**, type the following command:
```
docker run -t -i -v elmoutput:/home/jovyan/output/ -v elmwork:/home/jovyan/work/ -p 8888:8888 fmyuan2021/fasst_simulation_tools:latest
```

**if successful**, the following message will show in your terminal window,
<img width="893" alt="Screen Shot 2022-08-15 at 3 14 05 PM" src="https://user-images.githubusercontent.com/1952960/184701942-1266d7c9-a7a0-44ee-b018-4adb840fd449.png">

**AS hinted, do one of 3 methods, to lanuch jupyter notebook, in YOUR internet browser. The following will be showing, maybe slightly different in yours. AND thereforward you're going to do visiualization in this browser windows.

![Screen Shot 2022-08-15 at 11 25 39 AM](https://user-images.githubusercontent.com/1952960/184664973-a49114d5-6098-4d83-90d1-1360d9ae0b4a.png)

**NOTE that:** 2 blue-highlighted files, which are two main scripts to be run in this example.


## STEP 4 - *Example A.* Make 2 example Figures of publish-quality from ELM outputs.

### (1) click-open the script file, `run_plot_KG64_ELM_output.ipynb`, it shall be showing:

![Screen Shot 2022-08-15 at 11 39 07 AM](https://user-images.githubusercontent.com/1952960/184668708-65e1aaee-86a6-4460-b1f6-34771c924fdf.png)

NOTE: in the above screen-shot, there are 4 click-buttons highlighted in a yellow circle. Those 4 buttons are for running jupyter notebook scripts - if your mouse pointer hover on each one, it will show what would happen when click. 

### (2) For an example, if click that fast-forward-like button, it will run script in all-steps (blocks of scripts indiced in [], called cells in ipynb) at once. 
![Screen Shot 2022-08-15 at 11 53 00 AM](https://user-images.githubusercontent.com/1952960/184670980-19295de1-f382-4f1a-89b6-3479dc3e5a22.png)



And after successfully running script, it will show like following in this example.

![Screen Shot 2022-08-15 at 12 07 35 PM](https://user-images.githubusercontent.com/1952960/184672565-5eff1f1b-9d6f-4fc3-915a-4785ed04ef5d.png)

**NOTE:** You can check if there are 2 images of Figures generated from this script, in Docker Desktop App's VolELM_work directory, AND save them to your local file system if want to. 
<img width="1102" alt="Screen Shot 2022-08-15 at 12 13 49 PM" src="https://user-images.githubusercontent.com/1952960/184673451-971228f7-e694-4711-8e73-0d735b5bc399.png">




## STEP 4 - *Example B.* User-interactively visualize ELM variable.

### (1) click-open the script file, `ELM_plotting.ipynb`, it shall be showing:
![Screen Shot 2022-08-15 at 3 37 37 PM](https://user-images.githubusercontent.com/1952960/184705596-a36b1da4-5f9e-4924-ac90-ec7330119752.png)

### (2) For an example, if click that fast-forward-like button, it will run script in all-steps at once, and will plot ```**GPP**``` by default.
 
![Screen Shot 2022-08-15 at 3 43 31 PM](https://user-images.githubusercontent.com/1952960/184706152-97f46a3f-c9ae-44f4-a9f3-f9de6a5898c7.png)


### (3) Interactively choose a variable from a dropdown box.

Scrolling up to move your mouse pointer to cell [4], like
![Screen Shot 2022-08-15 at 3 36 38 PM](https://user-images.githubusercontent.com/1952960/184706775-ada1bdd7-b55d-4b1f-b2e8-4a7c2577cfb2.png)

By clicking the dropdown arrow, it will show whole list of variables from ELM outputs, and Choose one, such as ```TSOI```, the soil layered temperature, 
![Screen Shot 2022-08-15 at 3 53 06 PM](https://user-images.githubusercontent.com/1952960/184707732-4776292a-acf9-4530-b5cd-38f77cdbf158.png)


**AND**, then Clicking ```one-step advance button```, ![image](https://user-images.githubusercontent.com/1952960/184708495-bfd0578f-acac-494b-ac94-6ef3205a4857.png) in the upper bar, until end of script, it will plot like following:

![Screen Shot 2022-08-15 at 3 58 03 PM](https://user-images.githubusercontent.com/1952960/184708539-1f009607-8864-4948-b1a0-d76a55e2dba2.png)

***Customizing by editing***

     - ```variable_name_user=```, if already known a variable name (i.e. not from the above dropdown list)

     - ```variable_unit```, if don't use that from output, and you know. Usually that from output not known.

     - ```variable_muliplier=',   anything but 1 for better plotting by scaling data

     - ```yr_start=',  year starting to plot (greater than min. year in the output)

     - ```yr_end=', year ending to plot (less than max. year in the output)



