## Setting up Smartcam package

Install the docker oackage for ubuntu on the Kria terminal.

```bash
sudo snap install docker
```

Add a group user.

```bash
sudo addgroup docker
```

you may be prompted to enter password.

Add a user into the group

```bash
sudo adduser $USER docker
```

Enable docker.

```bash
sudo snap enable docker
```

Pull the latest image file for smartcam

```bash
docker pull xilinx/smartcam:2022.1
```

Run the following commad to give mintor access to the docker image

```bash
xhost +local:
```

Run the following to start the docker image
```bash
docker run \
--env="DISPLAY" \
-h "xlnx-docker" \
--env="XDG_SESSION_TYPE" \
--net=host \
--privileged \
--volume="$HOME/.Xauthority:/root/.Xauthority:rw" \
-v /tmp:/tmp \
-v /dev:/dev \
-v /sys:/sys \
-v /etc/vart.conf:/etc/vart.conf \
-v /lib/firmware/xilinx:/lib/firmware/xilinx \
-v /run:/run \
-it xilinx/smartcam:2022.1 bash
```