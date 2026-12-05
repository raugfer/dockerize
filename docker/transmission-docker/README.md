# Running transmission in docker

This is a Dockerfile to dockerize a transmission session

## Usage

Build the image locally

    $ docker build -t transmission .

Create the settings folder

    $ mkdir -p $HOME/.config/dockerize/transmission/ $HOME/Downloads/

Start the container

    $ docker run \
        -d \
        --rm \
        --name transmission \
        -e DISPLAY \
        -v /tmp/.X11-unix/:/tmp/.X11-unix/ \
        -v $HOME/.config/dockerize/transmission/:/home/ubuntu/.config/transmission/ \
        -v $HOME/Downloads/:/home/ubuntu/Downloads/ \
        --device /dev/dri \
        transmission
