# Ubuntu 14.04 LTS

## `docker-engine`

### Install Dependencies

```bash
$ sudo apt-get update
$ sudo apt-get install linux-image-generic-lts-trusty linux-headers-generic-lts-trusty xserver-xorg-lts-trusty libgl1-mesa-glx-lts-trusty
$ sudo shutdown -r now
```

### Add the Docker GPG Key

```bash
$ sudo apt-key adv --keyserver hkp://pgp.mit.edu:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
```

### Add the Docker Repository

```bash
$ sudo touch /etc/apt/sources.list.d/docker.list
$ sudo vi /etc/apt/sources.list.d/docker.list
```

#### `docker.list` Contents

```bash
deb https://apt.dockerproject.org/repo ubuntu-trusty main
```

### Install Docker

```bash
$ sudo apt-get update
$ sudo apt-get install docker-engine
$ sudo systemctl enable docker
$ sudo service docker start
```

### Test Installation

```bash
$ sudo docker run hello-world
```

## `docker-compose`

### Install Dependencies

```bash
$ sudo apt-get install python-dev python-setuptools
```

### Install `pip`

```bash
$ sudo easy_install pip
```

### Install Docker Compose

```bash
$ sudo pip install docker-compose
```