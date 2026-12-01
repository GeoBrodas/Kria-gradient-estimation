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

## Load KV26 smart camera application firmware

Install the KV260-smartcam-firmware
```bash
sudo apt install xlnx-firmware-kv260-smartcam
```

Check if smartcam is already loaded onto slot 0
```bash
sudo xmutil listapps
```

Unload the current application (if any) and load the `kv260-smartcam`
```bash
sudo xmutil unloadapp
sudo xmutil loadapp kv260-smartcam
```

## Install the docker image for smartcam application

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

Run the stream 
```bash
smartcam --mipi -W 1920 -H 1080 -r 30 --target rtsp
```

The stream will be then ready on a RTSP Url.

> Make sure that your on the same network while viewing the stream. During the testing, we used another PC connected to the same network via ethernet.

## Viewing the camera stream

We tried using VLC media player to view the stream, but it seems like the packet stream stops after two seconds. Another alternative is using `FFplay` in windows terminal.

Install FFplay using winget on windows powershell
```bash
winget install --id=Gyan.FFmpeg -e
```

Test if Kria board is in same network  by pinging
```
ping -c <KV260 address>
```

Open stream using FFplay using the following command
```bash
ffplay rtsp://<Kria Address>:554/test
```

You can play around ffplay to improve stream delay
```bash
ffplay -rtsp_transport tcp -fflags nobuffer -flags low_delay -framedrop -probesize 32 -analyzeduration 0 rtsp://<Kria address>:554/test
```