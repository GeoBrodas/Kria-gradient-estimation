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