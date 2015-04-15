## Overview
This wiki page contains info related to building, running, and managing Docker containers.

## SSH into Docker container
To debug the Docker build, sometimes it helps to SSH into the container and see what's going on.

    $ docker exec -it <container id> bash
