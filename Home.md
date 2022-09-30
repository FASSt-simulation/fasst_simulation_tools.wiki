# Quick Start Instructions for ELM Demos
Wiki pages demonstrating how to run example ELM single-pixel or ensemble simulations within a [Docker environment](https://www.docker.com/)

Some resources to learn more about Docker (right-click, open in a new tab): <br>
[Docker for beginners](https://docker-curriculum.com/) <br>
[Docker for Dummies](https://dev.to/stevenmcgown/docker-for-dummies-2bff)

## Setting up your Docker Environment
[Docker](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Setting-up-your-Docker-desktop)
Instructions for getting your local Docker environment setup to run ELM demos <br>

**Note:** We have created two different ELM containers - one for computers with standard AMD64 processors (most users) and one for newer Apple computers running Apple Silicon chips (i.e. ARM64). We have provided instructions in the relevant locations for how to run the tutorials depending on which version you are using for the Workshop

**Background on the Workshop Docker "stack":** <br>
We have designed the workshop materials and tutorials to use two main Docker images, one for running the ELM model and a second one used to analyze ELM simulation output in Jupyter-Lab as well as to configure custom parameter experiments. You can think about this as a "stack" of two different containers that can either be run in sequential order (i.e. run the ELM container, once complete run the jupyter-lab container to analyze the output) or can be used at the same time on a single computer. This allows a user to be running ELM simulations while also exploring output of a previous simulation in the jupyter-lab environment. Below we provide instructions for setting up and running ELM simulations in Docker as well as starting and using the Jupyter-Lab environment.  _**Note: because we are using Docker, users do not need to install Python or any special libraries on their computers, just the [Docker Desktop application](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Setting-up-your-Docker-desktop). Everything needed to run the model or launch jupyter-lab is contained within the two containers**_

<br>

[Helpful Docker commands](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Helpful-Docker-Commands) for managing your Docker environment: 

<br>

## NGEE-Arctic ELM Docker Demos
[Downloading Demo Met Data](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Downloading-NGEE-Arctic-Demo-Met-Data)
Instructions for downloading the met forcing data for the NGEE Docker demos

[NGEE-Arctic ELM Docker Demos](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/NGEE-Arctic-Demos)
A collection of examples demonstrating how to run single-pixel ELM simulations at the core NGEE-Arctic study sties

**Note:**
NGEE-Arctic ELM demos are provided for the Utqiagvik and the Seward Peninsula sites.  The site options are: "beo", "council", "kougarok", and "teller". These are used with the --site_name option in **OLMT_docker_example.sh** script to select the site for each simulation.

[Analyzing Output in Jupyter-Lab](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Analyzing-ELM-Output-in-Jupyter-Lab)
Instructions for using the NGEE-Arctic [jupyter-lab](https://jupyter.org/) container to view and analyze model output

<br>
<br>

## FASSt-simulation ELM Ensemble Demos
Instructions for setting up a work environment and running single-pixel, one or many ensemble simulations of ELM on modex.bnl.gov using the [OLMT tool](https://github.com/dmricciuto/OLMT)

[Environment setup](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Setting-up-your-environment-to-run-OLMT-w--ELM-on-modex)

<br>

[Basic simulation](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki/Basic-OLMT-simulation-on-modex.bnl.gov)
