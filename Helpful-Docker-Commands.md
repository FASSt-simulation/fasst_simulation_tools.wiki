## A few helpful commands for managing your Docker environment <br>

You can cleanup ([prune](https://docs.docker.com/config/pruning/)) your environment to remove any images that are unused by taking up space on your computer

To cleanup unused images:
```
docker image prune
```

To cleanup old volumes:
```
docker volume prune
```

You can remove any containers you arent using, however (warning!!) this would remove your ELM or Jupyter containers if not running:
```
docker container prune
```

You can cleanup everything at once using:
```
docker system prune
```
The docker system prune command is a shortcut that prunes images, containers, and networks. Volumes are not pruned by default, and you must specify the `--volumes` flag for docker system prune to prune volumes, e.g. 

```
docker system prune --volumes
```

<br>

[Return to Home](https://github.com/FASSt-simulation/fasst_simulation_tools/wiki)