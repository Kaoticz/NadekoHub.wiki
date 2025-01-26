## About the Dockerfile

While NadekoHub is not intended to be run through Docker, it's possible to do so and even debug it through Docker. The following steps describe how to execute NadekoHub on Docker, assuming a Linux host that runs an X11 server for graphical rendering.

### Allow Docker to access the X server on your host

```bash
xhost +local:docker
```

### Build the image

If you want to execute NadekoHub in Debug mode, navigate to the directory with the `Dockerfile` file and run:

```bash
docker build -t nadekohub ./
```

Otherwise, if you want to execute it in Release mode, run:

```bash
docker build -t nadekohub ./ --build-arg DOTNET_BUILD=Release
```

### Start the container

If you created an image for Debug mode, run:

```bash
docker run -it \
    -e DISPLAY=$DISPLAY \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v $HOME/Documents/NadekoHubDebug:/home/nadekohub_user/Documents/NadekoHubDebug \
    nadekohub
```

Otherwise, if you created an image for Release mode, run:

```bash
docker run -it \
    -e DISPLAY=$DISPLAY \
    -v /tmp/.X11-unix:/tmp/.X11-unix \
    -v $HOME/.config/NadekoHub:/home/nadekohub_user/.config/NadekoHub \
    nadekohub
```