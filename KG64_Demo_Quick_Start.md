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
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/download_elm_singlesite_forcing_data.sh
```

**Step 5. Run the model using OLMT. This example using the built-in script OLMT_docker_example.sh** <br>
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/OLMT_docker_example.sh
```
This run is setup as follows: <br>
initial spinup years: 200 <br>
final spinup years: 600 <br>
transient run: 1850-2015 <br>

<br>

For a shorter run you can use:
```
docker run -t -i --hostname=docker --user modeluser -v elmdata:/inputdata -v elmoutput:/output fasstsimulation/elm-builds:elm_v2-for-ngee /scripts/OLMT_docker_example_short.sh
```
This shorter run is setup as follows: <br>
initial spinup years: 75 <br>
final spinup years: 250 <br>
transient run: 1850-2015 <br>

<br>

Once running, you should see output similar to below once the ELM simulations start

![Screen Shot 2022-06-29 at 9 56 12 AM](https://user-images.githubusercontent.com/3067369/176454719-93ce4652-f5bb-492c-a2e4-c1ab631b28eb.png)


**Step 6. Start Jupyter-Lab environment to interact with the simulation outputs. May want to start this in a separate terminal window** <br>
```
docker run -p 8888:8888 -v elmoutput:/home/jovyan/output fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```

<br>

NOTE: You can download the container ahead of time by running:

```
docker pull fasstsimulation/fasst_simulation_tools:fasst_jupyterlab
```

<br>

Running this command will start a Jupyter-Lap Docker environment. e.g. 

![Screen Shot 2022-06-29 at 9 50 36 AM](https://user-images.githubusercontent.com/3067369/176453326-faacd81e-1c2b-4289-ab24-a0b0e792b9ed.png)

To access this environment just copy and paste the "http://127.0.0.1:8888/lab?token=..." URL into your browser.  For example in this case,
```
http://127.0.0.1:8888/lab?token=26875ccc8cf654290e7da5c189ce257ef2f4291b2e847d92
```
![Screen Shot 2022-06-29 at 9 52 54 AM](https://user-images.githubusercontent.com/3067369/176453749-32fc7031-8175-45f2-ab1a-7c50f5d4f0d4.png)

Then hit "enter" to run the Jupyter-Lab environment. You should see a Jupyter-Lab environment, e.g. 

![Screen Shot 2022-06-29 at 9 53 49 AM](https://user-images.githubusercontent.com/3067369/176454076-ac158856-c052-4fbc-90c9-b3cbe31d27a8.png)

**Step 7. Run the example plotting script in Jupyter-Lab** <br>

![Screen Shot 2022-06-29 at 9 58 03 AM](https://user-images.githubusercontent.com/3067369/176455393-4e22f5ae-304c-42bf-84a4-e457912ed9e5.png)

![Screen Shot 2022-06-29 at 9 58 54 AM](https://user-images.githubusercontent.com/3067369/176455420-d7284dda-a99f-49d3-b754-9a2e526f9318.png)

![Screen Shot 2022-06-29 at 9 59 59 AM](https://user-images.githubusercontent.com/3067369/176455558-9d37aead-2840-4363-8349-80a6762af36f.png)

![C and N budgets](https://user-images.githubusercontent.com/3067369/176496034-1a81ff71-6301-471d-8eec-56d8cb835a83.png)


You can download the plots to your local host machine by right-clicking on the simulation plots and selecting "Download"
![Screen Shot 2022-06-29 at 10 02 13 AM](https://user-images.githubusercontent.com/3067369/176456084-4990a25f-a776-426a-b2a3-93f08e2c8253.png)

