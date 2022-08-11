This example runs a single-pixel ELM v2 simulation at the Utqiagvik BEO study site. The simulation is created, configured, and executed using the [Offline Land Model Testbed](https://github.com/dmricciuto/OLMT) developed and maintained by Dan Ricciuto ([ricciutodm@ornl.gov](mailto:ricciutodm@ornl.gov)).

## Quick Start Example

### Step 1. Download or update your local copy of the ELM Docker container

```
docker pull fasstsimulation/elm-builds:elm_v2-for-ngee
```

### Step 2. Create docker volume named "elmdata"

```
docker volume create elmdata
```

### Step 3. XX